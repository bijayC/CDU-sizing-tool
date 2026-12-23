# CDU Sizing Tool

A free browser tool for concept sizing of data center liquid cooling loops and Coolant Distribution Units (CDUs).
Enter the IT load, temperatures, coolant and piping. It shows required flows, return temperatures, velocity, pressure drop, pump power and engineering warnings in SI or IP units.

**Use it online:** https://bijayc.github.io/CDU-sizing-tool/

**Use it offline:** download `cdu_sizing_tool.html` and double-click it. It is one file, needs no installation or internet connection, and sends no data anywhere.

> **For concept sizing and learning only.** Results are estimates, not a substitute for review by a qualified engineer or for vendor data. See [Limits](#7-limits).

The rest of this page documents the equations and assumptions so you can check them by hand.

All formulas are in the `<script id="engine">` block of that file, separate from the interface code.
Calculations run in SI. Units convert only for display.

## 1. Key assumptions

| Topic | What the tool does |
|---|---|
| Heat captured by liquid | **100% of the load entered goes into the secondary coolant.** In many direct-to-chip systems part of the IT heat is still removed by air, so enter only the liquid-cooled load. |
| Approach temperature | Applied at the **hot end** of a counterflow exchanger: `T_FWS,return = T_sec,return − approach`. This is what fixes the FWS return temperature and flow. Many CDU datasheets quote approach at the **cold end** (`T_sec,supply − T_FWS,supply`), so the tool shows that figure separately. |
| Active and standby CDUs | The N active CDUs carry the full load. Standby CDUs carry none. Load per CDU with all installed units running is also listed. |
| Flow in the pipe | One CDU's flow by default, meaning each CDU has its own loop. Choose "Total flow (common header)" if all CDUs share the pipe. |
| Component ΔP | Entered as the value **at the current design flow**. It does not rescale when a different ΔT, load or CDU count changes that flow. The system curve does scale it. |
| Pump heat | Not added to the FWS load. At the defaults it is about 0.6% of the IT load. |

## 2. Heat balance

```
ṁ_sec = Q / (Cp_sec · ΔT_sec)            V̇ = ṁ / ρ
T_sec,return = T_sec,supply + ΔT_sec
T_FWS,return = T_sec,return − approach
ΔT_FWS = T_FWS,return − T_FWS,supply
ṁ_FWS = Q / (Cp_FWS · ΔT_FWS)
Per CDU = total / N
```

The displayed check recomputes `ρ·V̇·Cp·ΔT` on each side. Both loops are sized from the same Q, so it confirms consistent arithmetic, not real exchanger performance.

```
LMTD = (ΔT_hot − ΔT_cold) / ln(ΔT_hot / ΔT_cold)      UA = Q_CDU / LMTD
Effectiveness = max(ΔT_sec, ΔT_FWS) / (T_sec,return − T_FWS,supply)
```

## 3. Hydraulics (secondary loop)

```
D  = OD − 2 · wall                        ASME B36.10M Schedule 40
v  = V̇ / (π D² / 4)
Re = ρ v D / μ
f  = 64 / Re                              Re < 2300
f  = 0.25 / [log10(ε/(3.7 D) + 5.74/Re^0.9)]²      Re ≥ 4000, Swamee-Jain
f  = linear blend of f(2300) and f(4000)  2300 ≤ Re < 4000
ΔP_pipe  = f (L/D) (ρ v² / 2)             Darcy friction factor, not Fanning
ΔP_total = ΔP_pipe + ΔP_components
Head     = ΔP_total / (ρ g)
P_hydraulic = V̇_CDU · ΔP_total            P_shaft = P_hydraulic / η_pump
```

The blend is my addition: neither formula holds in the transitional range, and it avoids a jump in ΔP. Swamee-Jain is normally quoted for 5,000 < Re < 10⁸.

System curve: `ΔP = ΔP_design · (V̇ / V̇_design)²`. The chart's data table also shows ΔP with `f` recalculated at each flow. Static head is zero (closed loop).

| NPS | 1.5 | 2 | 2.5 | 3 | 4 | 6 | 8 |
|---|---|---|---|---|---|---|---|
| ID (in) | 1.610 | 2.067 | 2.469 | 3.068 | 4.026 | 6.065 | 7.981 |

| Material | Stainless steel | Copper | Carbon steel |
|---|---|---|---|
| Roughness ε (mm) | 0.015 | 0.0015 | 0.045 |

Copper also uses the Schedule 40 IDs. Type K, L or M copper tube has different IDs.
Roughness values are for clean, new pipe.

## 4. Fluid properties

Each loop's properties are evaluated at its mean temperature. T is in °C.

**Water, 0 to 100 °C**

```
ρ  = (999.83952 + 16.945176 T − 7.9870401e-3 T² − 46.170461e-6 T³
      + 105.56302e-9 T⁴ − 280.54253e-12 T⁵) / (1 + 16.879850e-3 T)          kg/m³   Kell (1975)
Cp = 4.2174356 − 0.0056181625 T + 0.0012992528 T^1.5
      − 0.00011535353 T² + 4.14964e-6 T^2.5                                 kJ/kg·K
μ  = 1.002 · 10^[ (20−T)/(T+96) · (1.2364 − 1.37e-3 (20−T) + 5.7e-6 (20−T)²) ]   mPa·s   Kestin et al. (1978)
```

**PG25 and PG30** (percent by **volume**), with θ = T − 32.5

```
ρ  = a0 + a1 θ + a2 θ² + a3 θ³          kg/m³
Cp = b0 + b1 θ + b2 θ² + b3 θ³          J/kg·K
μ  = exp(c0 + c1 θ + c2 θ² + c3 θ³)     Pa·s
```

| | PG25 | PG30 |
|---|---|---|
| a0, a1, a2, a3 | 1018.236, −0.4825965, −2.537255e-3, −2.775771e-9 | 1022.382, −0.5092749, −2.554698e-3, −4.818759e-9 |
| b0, b1, b2, b3 | 3943.720, 2.468062, 5.969109e-6, 5.646030e-8 | 3882.232, 2.747472, 3.633972e-5, −2.757164e-7 |
| c0, c1, c2, c3 | −6.393651, −0.02831088, 2.094397e-4, −1.001816e-6 | −6.208485, −0.03072816, 2.303537e-4, −1.086869e-6 |

Source: CoolProp's `APG` fluid, fitted to ASHRAE Handbook propylene glycol tables, evaluated at 25% and 30%. These are for uninhibited glycol; inhibited products differ slightly.

**Dielectric / PAO.** These are generic placeholder values for a 2 cSt PAO, **not taken from a supplier datasheet**. Replace them under "Override Fluid Properties" before relying on a result.

```
ρ  = 798 − 0.70 (T − 15.6)              kg/m³
Cp = 2040 + 4.1 T                       J/kg·K
log10(log10(ν + 0.7)) = A − B log10(T + 273.15)     through 5.1 cSt at 40 °C and 1.7 cSt at 100 °C;  μ = ν ρ
```

An overridden property stays fixed as temperature changes. Changing that loop's coolant clears its overrides.

## 5. Checks

| Check | Critical | Caution | Note |
|---|---|---|---|
| Velocity | > 3.0 m/s | > 2.4 m/s | < 0.6 m/s |
| Pinch point | `T_FWS,supply ≥ T_sec,supply − approach` | | |
| Flow regime | | Re < 2300 | 2300 ≤ Re < 4000 |
| Redundancy | | | N+0 |

Velocity limits are held in m/s, so they read 9.84, 7.87 and 1.97 ft/s in IP units.
When the pinch check fails, treat all FWS results as invalid.

## 6. Worked example (defaults)

1,000 kW, 2 active CDUs, 32 °C supply, ΔT 10 °C, FWS 25 °C, approach 5 °C, PG25 / water, NPS 4 stainless, 60 m loop, 150 kPa components, 65% pump efficiency.

| Step | Calculation | Result |
|---|---|---|
| PG25 at 37 °C | correlations above | ρ 1016.01 kg/m³, Cp 3954.8 J/kg·K, μ 1.4782 mPa·s |
| Secondary mass flow | 1,000,000 / (3954.8 × 10) | 25.286 kg/s |
| Secondary flow | 25.286 / 1016.01 | 1,493.2 LPM total, 746.6 LPM (197.2 GPM) per CDU |
| FWS return | 32 + 10 − 5 | 37 °C, so ΔT is 12 °C |
| Water at 31 °C | correlations above | ρ 995.34 kg/m³, Cp 4178.9 J/kg·K |
| FWS flow | 1,000,000 / (4178.9 × 12) / 995.34 | 1,202.1 LPM total, 601.0 LPM (158.8 GPM) per CDU |
| LMTD, UA | (7 − 5) / ln(7/5); 500 / 5.944 | 5.944 °C; 84.1 kW/K per CDU |
| Velocity | 0.0124435 / (π × 0.10226² / 4) | 1.515 m/s |
| Reynolds number | 1016.01 × 1.515 × 0.10226 / 0.0014782 | 106,488 |
| Friction factor | Swamee-Jain, ε/D = 1.467e-4 | 0.01851 |
| Pipe ΔP | 0.01851 × (60 / 0.10226) × 1016.01 × 1.515² / 2 | 12.66 kPa |
| Total ΔP | 12.66 + 150 | 162.66 kPa (23.59 PSI) |
| Pump power | 0.0124435 × 162.66; / 0.65 | 2.02 kW hydraulic, 3.11 kW shaft per CDU |

## 7. Limits

Suited to concept sizing. It does not model exchanger plate geometry, fouling, part-load control, pump curves, NPSH, motor or drive losses, primary-side ΔP, or parallel rack branch balancing. Confirm final selections with vendor data.

## License

[MIT](LICENSE)
