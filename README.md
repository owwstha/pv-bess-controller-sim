# PV + BESS Microgrid in Simulink

A single-phase 230 V / 50 Hz microgrid with a PV array, a battery energy storage system (BESS) and a grid-tied inverter. It runs grid-connected, islands itself when the grid fails, and resynchronises and reconnects when the grid returns. It is a switching model: real IGBT bridges from Simscape Electrical > Specialized Power Systems, simulated at a 2 µs fixed step.

## Features

- **PV**: library PV Array block + boost converter with perturb-and-observe MPPT
- **BESS**: library Li-ion Battery block + bidirectional half-bridge DC-DC that holds the 400 V DC link in every mode
- **Inverter**: H-bridge, unipolar PWM at 10 kHz, LCL filter with passive damping
- **Grid-connected**: grid-following PQ control (SOGI-PLL + proportional-resonant current loop)
- **Islanded**: grid-forming droop control (PR voltage loop) with secondary frequency and voltage restoration
- **Protection**: under/over-voltage, under/over-frequency, ROCOF and manual islanding, IEEE 1547-style thresholds
- **Resynchronisation**: phase, voltage and frequency matching before the PCC breaker recloses
- **Energy management**: self-consumption, battery SOC and power limits, PV curtailment, load shedding

| Item | Rating |
| --- | --- |
| Grid | 230 V RMS, 50 Hz, single phase, 0.1 Ω + 1 mH line |
| PV array | 10 series × 2 strings of 250 W modules, about 5 kW, MPP about 305 V |
| Battery | Li-ion, 200 V, 25 Ah (5 kWh), starts at 60 % SOC |
| DC link | 400 V, 3 mF |
| Inverter | H-bridge, 10 kHz, LCL filter (3 mH, 20 µF + 2 Ω, grid-side 1 mH) |
| Loads | Load 1: 2 kW + 0.5 kVAr (critical). Load 2: 2 kW + 0.25 kVAr (sheddable) |

## Model layout

The top level has three bands: the circuit, one row of controller subsystems, and four scopes.

```mermaid
flowchart LR
    subgraph POWER["Power stage"]
        direction LR
        PV["PV array<br/>about 5 kW"] --> BOOST["Boost<br/>MPPT duty"] --> DC["DC link<br/>400 V, 3 mF"]
        BAT["Battery<br/>Li-ion 5 kWh"] --> BESS["BESS DC-DC<br/>half bridge"] --> DC
        DC --> INV["Inverter<br/>H-bridge + LCL"] --> PCC["PCC<br/>breaker"] --> GRID["Grid<br/>line + source"]
        INV --> LOADS["Loads<br/>1 + 2 (shed)"]
    end
    subgraph CTRL["Control row (MATLAB Function subsystems)"]
        direction LR
        SCN["Scenario"] ~~~ MPPT["MPPT"] ~~~ BC["BESS ctrl"] ~~~ IC["Inverter ctrl"] ~~~ CC["Central:<br/>protection + EMS"] ~~~ PWM["PWM"]
    end
    POWER -- "measurements (Goto)" --> CTRL
    CTRL -- "gates, breaker commands (From)" --> POWER
```

## Power stage

Everything electrical shares one 400 V DC link: PV and battery feed it through their DC-DC converters and the inverter draws from it.

| Part | What it does |
| --- | --- |
| PV array | Irradiance from the scenario, cell temperature `P.pv.T`. PV capacitor pre-charged to the MPP voltage |
| Boost converter | Low-side IGBT, high-side diode. Duty set by MPPT |
| Battery | Internal resistance inside the block. Measurement bus goes to the DC Side scope |
| BESS DC-DC | Synchronous half bridge, bidirectional. Holds the DC link at 400 V in every mode |
| DC link | Pre-charged to 400 V |
| Inverter | H-bridge with unipolar PWM. Gates are blocked during a black transfer |
| LCL filter | 2 Ω resistor damps the 1.3 kHz resonance. Filter-capacitor voltage is the microgrid bus `vbus` |
| Loads | Parallel RL. Load 2 switches on at 0.8 s and is shed in island |
| PCC | Breaker commanded by protection. `vg` is measured grid-side, so it shows the grid while islanded |
| Grid | Scenario block sets the grid voltage, including fault and phase jump |

## Controllers

| Subsystem | Inputs | Outputs | Logic |
| --- | --- | --- | --- |
| Grid & Test Scenario | clock | `vgrid_src`, `G`, `ld2_cmd`, `isl_cmd` | Grid voltage (fault, phase jump, optional frequency event), irradiance step, load 2 and manual island commands |
| MPPT (P&O) | `Vpv`, `Ipv`, `Vdc`, `Ppv_lim` | `D_pv`, `Ppv` | P&O on boost duty, every 10 ms, step 0.004. Curtails (moves right of the MPP) when PV power > `Ppv_lim` or Vdc > 450 V |
| BESS Controller | `Vdc`, `Vbat`, `Ibat`, `pq`, `Ppv`, `blim` | `d_bat`, `Pbat`, `SOC` | Outer DC-link PI (with inverter-minus-PV feed-forward) sets battery power, inner current PI sets duty. Power clamped to `blim`. SOC by coulomb counting |
| Inverter Controller | `vbus`, `vg`, `iinv`, `iload`, `igrid`, `Vdc`, `mode`, `PQref` | `m_inv`, `en_inv`, `vf`, `pq`, `Vpk`, `freq` | Two SOGI-PLLs (bus and grid). Mode 0: grid-following PQ with PR current loop. Modes 2 and 3: grid-forming droop with PR voltage loop, plus phase pull for resync. Also does power metering |
| Central Controller > Protection & Islanding | `vf`, `isl_cmd` | `brk_pcc`, `mode`, `trip` | Trip timers, mode state machine, reclosing |
| Central Controller > Energy Management System | `mode`, `SOC`, `pq`, `Ppv`, `Pbat`, `vf`, `ld2_cmd` | `PQref`, `Ppv_lim`, `blim`, `brk_ld2`, `shed`, `Pflow`, `Qflow` | Grid-connected: inverter covers local P and Q (self-consumption) within battery SOC and power limits. Islanded: curtails PV when the battery is full and sheds load 2 when it can't cover the load |
| PWM Generator | `m_inv`, `en_inv`, `D_pv`, `d_bat` | `g_inv`, `g_pv`, `g_bat` | One 10 kHz triangle carrier, control samples at its peaks and valleys |

## Operating modes and protection

```mermaid
stateDiagram-v2
    direction LR
    GC: Grid-connected (0)<br/>PQ current control
    TR: Transfer (1)<br/>gates off, PCC opening
    IS: Islanded (2)<br/>grid-forming droop
    RS: Resynchronising (3)<br/>phase pulled to grid
    [*] --> GC
    GC --> TR: protection trip
    TR --> IS: after 20 ms
    GC --> IS: manual island (seamless)
    IS --> RS: grid healthy for 0.3 s
    RS --> IS: grid fails again
    RS --> GC: in sync 40 ms, reclose
```

1. Trip: while grid-connected, bus voltage and frequency are monitored. UV trips below 0.5 pu after 20 ms or below 0.88 pu after 100 ms, OV above 1.2 pu after 10 ms or above 1.1 pu after 100 ms. Frequency outside 49.3 to 50.5 Hz or ROCOF above 2 Hz/s trips after 100 ms. Trips are ignored for 100 ms after start or reclosing.
2. Transfer: the PCC breaker opens at the next current zero and the inverter gates are blocked for 20 ms, so it never feeds the fault.
3. Island: the inverter switches to grid-forming from the last bus phase and ramps its voltage up over 20 ms. Droop and secondary control hold 50 Hz and 230 V, and the battery covers the gap between PV and load.
4. Wait: the grid side (`vg`) has to stay within 0.95 to 1.05 pu and 49.7 to 50.3 Hz for 0.3 s.
5. Resync: the inverter runs up to 1 Hz faster than the grid to close the phase gap and matches the grid amplitude. Once phase error is under 3°, voltage error under 5 % and frequency error under 0.1 Hz for 40 ms, the breaker recloses and the inverter goes back to PQ control from its present power.

A manual island (`isl_cmd`) skips the transfer step. Gates stay on, so the load sees no gap.

## Test scenario

The default 3 s run goes grid-tied, fault, island, grid back, resync, then grid-tied again. Each event time is a `P.scn` field, and setting it to `inf` turns that event off.

| Time (s) | Event | Parameter | Expected response |
| --- | --- | --- | --- |
| 0 | Start, grid-tied, load 1 only (2 kW) | - | Battery absorbs PV surplus |
| 0.05 | Inverter enabled | `t_inv_en` | Ramps to the load at 40 kW/s, grid exchange ~0 |
| 0.5 | Irradiance 1000 to 500 W/m² | `t_G`, `G1`, `G2` | MPPT settles on the new peak, battery charge drops |
| 0.8 | Load 2 on (4 kW total) | `t_load2` | Battery discharges ~1.5 kW |
| 1.2 | Grid fault to 0.2 pu | `t_fault`, `fault_depth` | UV trip in ~20 ms, gates blocked 20 ms, island at ~1.24 s |
| 1.8 | Grid restored, 40° phase jump | `t_clear`, `phase_jump` | Grid must stay healthy 0.3 s (`P.prot.t_rec`) |
| ~2.1 | Resync starts | - | Up to 1 Hz bus frequency offset pulls the phase in |
| ~2.5 | PCC recloses | - | Grid-tied again, near-zero inrush |

Other tests:

- Planned island: set `P.scn.t_isl = 1.0` and `P.scn.t_isl_end = 2.0`. Seamless transfer, trip code 6.
- Frequency event: set `t_fdev`, `t_fdev_end` and `df` (e.g. -0.8 Hz) to test the under-frequency trip.
- Load shedding: set `P.bat.SOC0 = 0.21`. Once islanded, the EMS sheds load 2 within 50 ms.
- PV curtailment: set `P.bat.SOC0 = 0.89`. Once islanded, the battery can't take the surplus, so PV gets cut back.
- Longer run: raise `P.Tsim`. Runtime scales roughly linearly.

## Mode and trip codes

| `mode` | Meaning |
| --- | --- |
| 0 | Grid-connected |
| 1 | Transfer (gates blocked, PCC opening) |
| 2 | Islanded |
| 3 | Resynchronising |

| `trip` | Cause |
| --- | --- |
| 1 | Under-voltage |
| 2 | Over-voltage |
| 3 | Under-frequency |
| 4 | Over-frequency |
| 5 | ROCOF |
| 6 | Manual island |

`trip` holds the last cause while islanded and clears on reclosing.

## Key parameters

| Group | Parameter | Default | Effect |
| --- | --- | --- | --- |
| Simulation | `P.Ts` / `P.Tc` / `P.Tsim` | 2 µs / 50 µs / 3 s | Power step, control step, stop time. Keep `Tc` = half the PWM period |
| Grid | `P.grid.Vrms`, `P.grid.L` | 230 V, 1 mH | Grid voltage and stiffness |
| PV | `P.pv.Ns`, `P.pv.Np` | 10, 2 | Array size (no rebuild) |
| PV | `P.pv.Voc`, `Isc`, `Vm`, `Im`, `Ncell` | 37.3 V, 8.8 A, 30.5 V, 8.2 A, 60 | Module data (rebuild needed) |
| Battery | `P.bat.Vnom`, `Q_Ah`, `SOC0` | 200 V, 25 Ah, 0.60 | Ratings, starting charge |
| Battery | `P.bat.Imax` | 25 A | Converter current limit |
| DC link | `P.dc.Vref`, `P.dc.Vov` | 400 V, 450 V | Set point; PV curtailed above `Vov` |
| Inverter | `P.inv.Imax`, `P.inv.Ioc` | 35 A, 55 A | Current reference limit; instantaneous gate block |
| Droop | `P.inv.mp`, `P.inv.nq` | 0.5 Hz, 5 % at 5 kW / 5 kVAr | Island droop; secondary control restores 50 Hz, 230 V |
| Protection | `P.prot.UV2`, `tUV2` | 0.5 pu, 20 ms | Fast UV trip |
| Protection | `P.prot.UV1`, `OV1`, `OV2` | 0.88, 1.10, 1.20 pu | Slower voltage bands |
| Protection | `P.prot.UF`, `OF`, `ROCOF` | 49.3 Hz, 50.5 Hz, 2 Hz/s | Frequency trips, 100 ms delay |
| Reclosing | `P.prot.t_rec` | 0.3 s | How long the grid must be healthy before reclosing (IEEE 1547 uses 300 s, shortened here for simulation) |
| Resync | `P.sync.dth`, `dV`, `df`, `thold` | 3°, 5 %, 0.1 Hz, 40 ms | Window to hold before reclosing |
| EMS | `P.ems.SOCmin`, `SOCmax` | 0.2, 0.9 | Battery SOC window |
| EMS | `P.ems.Pch_max`, `Pdis_max` | 4.5 kW each | Battery power limits |
| EMS | `P.ems.Pgrid_set` | 0 W | Grid export target; 0 = self-consumption |

Controller gains (`P.bc.*`, `P.inv.Kp*`, `Kr*`, `P.pll.*`) were tuned together.

## Known limitations

- Two SOC values: `SOC` (controller coulomb counting) and `bat_m` (Battery block). They agree only while both start from `P.bat.SOC0`.
- No PWM dead time, and no switching losses beyond the IGBT on-resistance.
- Load shedding latches until the grid returns. There is no automatic restore while islanded.
- Reclosing and trip times are shortened for simulation and are not grid-code values.
