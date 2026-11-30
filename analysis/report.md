# Microgrid Simulation: Results
 
| Time (s) | Event | Expected | Observed |
| --- | --- | --- | --- |
| 0-0.07 | Start-up, PLL lock, inverter on at 0.05 | Voltage and frequency settle, power ramps in | 325 V pk and 50 Hz by 0.07, inverter at 2 kW by 0.06 |
| 0-0.5 | PV at 1000 W/m² | About 5 kW from PV | 4.95-5.0 kW, Vpv around 300 V |
| 0.5 | Irradiance to 500 W/m² | PV halves, MPPT re-tracks | 2.5 kW within 20 ms |
| 0.8 | Load 2 on (4 kW total) | Inverter follows load, battery discharges | Inverter 2 to 4 kW in 50 ms, battery +1.5 kW |
| 0-1.2 | Self-consumption | Grid exchange near 0 | Pgrid about -50 W, Qgrid about 0 |
| 1.2 | Grid fault to 0.2 pu | UV trip, transfer, island | Trip (code 1) at 1.23, island (mode 2) at 1.25 |
| 1.25-1.27 | Grid-forming start | Bus back to 325 V pk | 325 V pk by 1.27, 340 V overshoot |
| 1.27-2.2 | Islanded | 230 V, 50 Hz, battery covers deficit | 322-326 V pk, 50 ±0.3 Hz, battery +1.6 kW |
| 1.8 | Grid back with 40° jump | Wait 0.3 s while healthy | Grid PLL settles by 1.9, resync starts at 2.2 |
| 2.2-2.82 | Resync | Phase pulled in, breaker recloses | Bus up to 51 Hz until 2.45, reclose at 2.82 |
| 2.82-3.0 | Grid-connected again | No inrush, back to PQ control | igrid near 0, trip clears |
 
## Scope results
 
Battery and grid power are positive when discharging and exporting.
 
**Figure 1: AC Side.** Bus and grid voltage, inverter/load/grid current, peak voltages, frequencies.
 
![Figure 1: AC Side](images/fig1_ac_side.png)
 
**Figure 2: Power Flow.** Active power, reactive power, inverter P/Q reference.
 
![Figure 2: Power Flow](images/fig2_power_flow.png)
 
**Figure 3: Control & Protection.** Mode and trip code, breaker and enable signals, duty cycles, irradiance.
 
![Figure 3: Control & Protection](images/fig3_control_protection.png)
 
**Figure 4: DC Side.** DC-link voltage, PV voltage, PV and battery current, battery voltage, estimated SOC, Battery block measurements.
 
![Figure 4: DC Side](images/fig4_dc_side.png)
 
## Grid-connected (0 to 1.2 s)
 
Start-up: both PLLs lock in about 70 ms. Frequency swings 43-57 Hz and peak-voltage estimate hits 365 V while they settle, but protection is blind for first 100 ms (`P.prot.t_arm`) so nothing trips. Grid carries the 2 kW load until inverter starts at 0.05 s, then power reference ramps in at 40 kW/s.
 
Steady state at 1000 W/m² (0.1 to 0.5 s):
 
| Quantity | Value |
| --- | --- |
| PV | 5.0 kW |
| Load | 2.0 kW, 550 VAr |
| Inverter | 2.0 kW, 190 VAr |
| Battery | -3.0 kW (charging) |
| Grid | -50 W, about 0 VAr |
| Inverter current | 12 A peak |
 
Inverter only supplies about 200 of the load's 550 VAr. Filter capacitor covers the other 330 VAr (230² × 2π × 50 × 20 µF = 332 VAr) and the EMS accounts for it, so grid Q stays at zero.
 
Irradiance step at 0.5 s: PV drops to 2.5 kW within 20 ms. Only battery charge changes (-3.0 to about -0.5 kW), AC side doesn't notice.
 
Load step at 0.8 s: load jumps to 4 kW while inverter ramps over 50 ms, so grid covers the gap briefly (Pgrid dips to -1.6 kW, back to zero by 0.87 s). Battery switches to discharging about 1.5 kW and inverter current doubles to 24 A peak. Load Q goes to 850 VAr, grid Q stays at zero.
 
The 3 A offset on `igrid` comes from the load model, not the inverter. Load 1's inductor is ideal, so the DC offset it picks up at switch-on never decays.
 
## Fault and islanding (1.2 to 1.27 s)
 
Fault detected in about 30 ms, load back at full voltage about 70 ms after the fault started.
 
| Time (s) | What happens | Evidence |
| --- | --- | --- |
| 1.200 | Grid drops to 0.2 pu (65 V pk), pulls the bus down | Fig. 1: `vbus`, `vg`, `Vpk` at 65 V |
| 1.20-1.23 | Inverter hits its 35 A limit pushing 4 kW into the sag | Fig. 1: `iinv` 35 A, `igrid` 30 A |
| 1.23 | UV trip, mode 1 (transfer) | Fig. 3: `trip` = 1 |
| 1.23-1.25 | Gates off, PCC opens at current zero, bus dead | Fig. 1 currents at 0, Fig. 3 `en_inv` gap |
| 1.25 | Mode 2: grid-forming, 20 ms voltage soft start | Fig. 3: `mode` = 2 |
| 1.27 | Bus at 325 V pk (340 V overshoot) | Fig. 1: `Vpk`(1) |
 
Detection takes 30 ms instead of the 20 ms in `tUV2` because SOGI amplitude estimate needs 5-10 ms to fall. PLLs swing 41-59 Hz during the sag, but the voltage trip fires well before any 100 ms frequency timer.
 
With gates off, battery absorbs all 2.5 kW of PV (-12 A) and Vdc rises to 411 V. When inverter picks up 4 kW, Vdc dips to 382 V. Both within ±5 %.
 
Loads see about 30 ms at 0.2 pu and 40 ms near zero, roughly 3.5 cycles. Most loads ride through that, anything needing uninterrupted supply wouldn't.
 
## Islanded (1.27 to 2.2 s)
 
| Quantity | Value | Comment |
| --- | --- | --- |
| Bus voltage | 322-326 V pk | Secondary control holds 230 V RMS |
| Bus frequency | 50 ±0.3 Hz | Droop sets it, secondary control brings it back |
| Inverter and load | 4.0 kW, 500 VAr inverter, 850 VAr load | Inverter supplies whatever load draws |
| PV | 2.5 kW | MPPT running, no curtailment |
| Battery | +1.6 kW, +7.5 A | 1.5 kW deficit plus ~100 W losses |
| Grid current | 0 | PCC open |
| `vg` | 65 V pk until 1.8 s | Fault still on the grid |
 
SOC is 60 % and the 1.5 kW deficit is well under the 4.5 kW discharge limit, so EMS doesn't curtail or shed anything. P reference just tracks inverter power so return to grid-following is bumpless. To test island EMS, rerun with `P.bat.SOC0 = 0.21` (shedding) or `0.89` (curtailment).
 
## Resync and reclosing (1.8 to 2.82 s)
 
Microgrid reconnects about 1 s after the grid returns, no inrush.
 
| Time (s) | What happens | Evidence |
| --- | --- | --- |
| 1.80 | Grid back at 325 V pk with a 40° phase jump | Fig. 1: `vg` out of step with `vbus` |
| 1.80-1.90 | Grid-side PLL re-locks (45-59.5 Hz swing, 370 V estimate overshoot) | Fig. 1: `freq`(2), `Vpk`(2) |
| 1.90-2.20 | Grid has to stay within 0.95-1.05 pu and 49.7-50.3 Hz for 0.3 s | Fig. 3: still mode 2 |
| 2.20 | Mode 3, resync starts | Fig. 3: `mode` = 3 |
| 2.20-2.45 | Bus runs 1 Hz above grid (`dwmax` limit) to pull phase in | Fig. 1: `freq`(1) at 51 Hz |
| 2.45-2.78 | Gap closing, frequency back to 50 Hz, waveforms overlap | Fig. 1: `vbus` hidden under `vg` |
| 2.82 | Phase < 3°, voltage < 5 %, frequency < 0.1 Hz for 40 ms: breaker closes | Fig. 3: `mode` and `trip` to 0, `brk_pcc` to 1 |
 
Bus sat at +1 Hz for about 0.25 s, which is about 90° of phase, so the real gap at 2.2 s was bigger than the 40° jump. Inverter angle drifts while islanded, so the gap at resync is basically random. A 180° gap would take about 0.5 s.
 
At reclose, grid current stays within a few amps of zero and P reference carries on from 4 kW without a step.
 
P and Q ripple between 2.2 and 2.45 s is a measurement artefact. The 20 ms averaging window doesn't cover a whole cycle at 51 Hz, so 100 Hz ripple leaks through.
 
## DC link, PV and battery
 
Battery converter holds the DC link at 400 V through every event. Apart from a 422 V peak at start-up, the only steady disturbance is the 100 Hz ripple any single-phase inverter puts on its DC side. Size matches ΔV = P / (2ωCV):
 
| Inverter power | Predicted ripple | Measured ripple |
| --- | --- | --- |
| 2 kW | ±2.7 V | about ±2.5 V |
| 4 kW | ±5.3 V | about ±5 V |
 
Worst transients are 411 V and 382 V, both during islanding.
 
PV: 5.0 kW at 1000 W/m² and 2.5 kW at 500 W/m², so MPPT tracking is near perfect. Vpv sits around 300 V (duty 0.25), Ipv drops from 17 to 8.3 A. Irradiance step makes Vpv ring briefly (345 V and 215 V spikes) from the 5 mH / 50 µF resonance at about 320 Hz. After that P&O dithers between 300 and 315 V in 1.6 V steps. Duty is fixed between steps, so Vpv also picks up DC-link ripple and disturbances.
 
Battery current follows the power balance and stays inside its limits:
 
| Period (s) | Ibat | Meaning |
| --- | --- | --- |
| 0-0.07 | -21 A | Charge limit, 4.5 kW / 217 V |
| 0.1-0.5 | -14 A | Charging the 3 kW PV surplus |
| 0.5-0.8 | -2 to -4 A | Small surplus after irradiance drop |
| 0.8-3.0 | +7 to +7.5 A | Covering the 1.5 kW deficit |
| 1.23-1.25 | -12 A | Absorbing all PV while gates are blocked |
 
Battery voltage goes from 217.6 to 215.3 V, consistent with the 0.08 Ω internal resistance (a 21 A swing predicts 1.7 V, trace shows 1.8 V). The ±3 A, 100 Hz ripple on current comes from the DC-link loop chasing bus ripple.
 
SOC estimate goes from 0.6 up to 0.60008 and down to 0.59993, which matches about 1.5 kJ moved (0.008 % of 5 kWh). Battery block agrees at 60 %. A 3 s run can't reach the SOC limits, so test those by changing `P.bat.SOC0`.
 
