---
layout: project
title: Converting a Car A/C System from R-134a to R-1234yf
description: Thermodynamic redesign of an automobile vapor-compression air-conditioning cycle for the low-GWP refrigerant R-1234yf, at the same cooling capacity and saturation temperatures.
technologies: [Thermodynamics, Vapor-compression refrigeration, Property tables, Python]
image: /assets/images/r1234yf-ts-diagram.png
imagealt: Hand-drawn T-s diagram of the R-1234yf refrigeration cycle showing the saturation dome, the evaporator at the bottom, the condenser at the top, the expansion valve and the compressor, with states 1, 2s, 2, 3 and 4
---

An automobile air-conditioning system is redesigned to run on R-1234yf in place of R-134a. The new system has to deliver the same 6.50 kW of cooling at the same evaporator and condenser temperatures. The question is: **what has to change in the hardware when only the refrigerant changes?**

*MAE 2210 Thermodynamics, Homework 11 · Fall 2026*

## Objective

- Find the R-1234yf operating pressures and pressure ratio.
- Fix all four thermodynamic states of the cycle using R-1234yf property tables only.
- Calculate mass flow, compressor power, COP, condenser heat rejection and compressor inlet volume flow.
- Compare against the supplied R-134a baseline and explain which components need to change.

## Given (Design Requirements and Assumptions)

| Parameter | Value |
|---|---|
| Evaporator cooling capacity, Q̇<sub>e</sub> | 6.50 kW |
| Evaporator saturation temperature, T<sub>e</sub> | 5 °C |
| Condenser saturation temperature, T<sub>c</sub> | 50 °C |
| Compressor inlet superheat / condenser outlet subcooling | 0 K / 0 K |
| Compressor isentropic efficiency, η<sub>c</sub> | 0.75 |
| Expansion valve | Isenthalpic (h<sub>4</sub> = h<sub>3</sub>) |

**Assumptions:** steady state; no pressure losses in the heat exchangers or lines; saturated vapor enters the compressor; saturated liquid leaves the condenser; kinetic and potential energy changes are negligible.

The cycle runs 1 → 2 → 3 → 4 → 1: compressor → condenser → expansion valve → evaporator.

![Cycle schematic: compressor, condenser, expansion valve and evaporator in a loop, with states 1 to 4]({{ "/assets/images/r1234yf-cycle-schematic.png" | relative_url }})

*Cycle schematic. Work Ẇ<sub>c</sub> goes into the compressor, heat Q̇<sub>c</sub> leaves at the condenser and heat Q̇<sub>e</sub> is absorbed from the cabin at the evaporator.*

**Property data:** R-1234yf saturation tables (ASHRAE Handbook data, course spreadsheet) and superheated-vapor tables (Chemours Opteon™ YF). The R-134a baseline values are the ones supplied with the assignment.

## Part A: Operating Pressures

Both saturation temperatures are table entries in the R-1234yf saturated-temperature table, so no interpolation is needed:

| | T<sub>sat</sub> | P<sub>sat</sub> (bar abs) |
|---|---|---|
| Evaporator, P<sub>1</sub> = P<sub>4</sub> | 5 °C | **3.731** |
| Condenser, P<sub>2</sub> = P<sub>3</sub> | 50 °C | **13.023** |

**Pressure ratio:**

r<sub>p</sub> = P<sub>2</sub> / P<sub>1</sub> = 13.023 / 3.731 = **3.49**

This is about 4% lower than R-134a (3.64). The two refrigerants have very similar vapor-pressure curves, which is why R-1234yf is called a "near drop-in" replacement.

## Part B: The Four Thermodynamic States

### State 1: saturated vapor at 5 °C

Read directly from the saturated table (g = saturated vapor):

h<sub>1</sub> = h<sub>g</sub> = **366.52 kJ/kg**  s<sub>1</sub> = s<sub>g</sub> = **1.5987 kJ/kg·K**  v<sub>1</sub> = v<sub>g</sub> = **0.048235 m³/kg**

### State 3: saturated liquid at 50 °C

h<sub>3</sub> = h<sub>f</sub> = **269.85 kJ/kg**

### State 4: after the expansion valve

The valve is isenthalpic, so h<sub>4</sub> = h<sub>3</sub> = **269.85 kJ/kg**. State 4 is at the evaporator pressure (5 °C), where h<sub>f</sub> = 206.51 and h<sub>g</sub> = 366.52 kJ/kg. Since h<sub>f</sub> < h<sub>4</sub> < h<sub>g</sub>, it is a two-phase mixture:

x<sub>4</sub> = (h<sub>4</sub> − h<sub>f</sub>) / (h<sub>g</sub> − h<sub>f</sub>) = (269.85 − 206.51) / (366.52 − 206.51) = **0.396**

### State 2s: isentropic compressor exit

At P<sub>2</sub> = 13.023 bar with s<sub>2s</sub> = s<sub>1</sub> = 1.5987 kJ/kg·K.

**Check the region first.** At 50 °C, s<sub>f</sub> = 1.2312 and s<sub>g</sub> = 1.6092 kJ/kg·K. Since

s<sub>f</sub> = 1.2312 < s<sub>2s</sub> = 1.5987 < s<sub>g</sub> = 1.6092

**state 2s lies inside the saturation dome, not in the superheated region.** The 13 bar superheated table agrees: its lowest entry (50 °C, just above T<sub>sat</sub> = 49.93 °C) already has s = 1.6090 > 1.5987.

This happens because R-1234yf's saturated-vapor line on the T-s diagram tilts slightly to the right as temperature rises (s<sub>g</sub> goes from 1.5987 at 5 °C to 1.6092 at 50 °C). A vertical, isentropic line starting on the vapor line therefore ends up just inside the dome. For R-134a, s<sub>g</sub> decreases slightly over this temperature range, so the same compression ends up superheated, as the baseline's h<sub>2s</sub> shows.

So use quality instead of superheated interpolation:

x<sub>2s</sub> = (s<sub>2s</sub> − s<sub>f</sub>) / (s<sub>g</sub> − s<sub>f</sub>) = (1.5987 − 1.2312) / (1.6092 − 1.2312) = **0.972**

h<sub>2s</sub> = h<sub>f</sub> + x<sub>2s</sub>(h<sub>g</sub> − h<sub>f</sub>) = 269.85 + 0.972 × (391.98 − 269.85) = **388.59 kJ/kg**

### State 2: actual compressor exit

Rearranging η<sub>c</sub> = (h<sub>2s</sub> − h<sub>1</sub>) / (h<sub>2</sub> − h<sub>1</sub>):

h<sub>2</sub> = h<sub>1</sub> + (h<sub>2s</sub> − h<sub>1</sub>) / η<sub>c</sub> = 366.52 + (388.59 − 366.52) / 0.75 = **395.94 kJ/kg**

h<sub>2</sub> > h<sub>g</sub>(50 °C) = 391.98, so the real exit state **is** superheated. That makes sense: the compressor's irreversibility adds entropy and pushes the state to the right, out of the dome. Linear interpolation in the 13 bar superheated table (very close to 13.023 bar) gives the discharge temperature:

| T (°C) | h (kJ/kg) |
|---|---|
| 50 | 392.0 |
| **T<sub>2</sub>** | **395.94** |
| 55 | 398.3 |

T<sub>2</sub> = 50 + 5 × (395.94 − 392.0) / (398.3 − 392.0) ≈ **53.1 °C**

### R-1234yf state table

| State | Description | P (bar abs) | T (°C) | Phase | h (kJ/kg) | Other |
|---|---|---|---|---|---|---|
| 1 | Compressor inlet | 3.731 | 5 | Saturated vapor | 366.52 | s = 1.5987 kJ/kg·K, v = 0.048235 m³/kg |
| 2s | Isentropic exit | 13.023 | 50 | Wet mixture, x = 0.972 | 388.59 | s = 1.5987 kJ/kg·K |
| 2 | Actual exit | 13.023 | ≈ 53.1 | Superheated vapor | 395.94 | |
| 3 | Condenser outlet | 13.023 | 50 | Saturated liquid | 269.85 | |
| 4 | Valve outlet | 3.731 | 5 | Wet mixture, x = 0.396 | 269.85 | |

![Hand-drawn T-s diagram of the R-1234yf cycle]({{ "/assets/images/r1234yf-ts-diagram.png" | relative_url }})

*Hand-drawn T-s sketch of the R-1234yf cycle (not to scale). In the real property data, 2s sits just inside the saturated-vapor line (x<sub>2s</sub> = 0.972), so close that it is drawn on the line here. The actual compressor exit 2 is superheated.*

## Part C: R-1234yf System Performance

| Quantity | Equation | Result |
|---|---|---|
| Refrigeration effect | q<sub>e</sub> = h<sub>1</sub> − h<sub>4</sub> = 366.52 − 269.85 | **96.67 kJ/kg** |
| Mass flow rate | ṁ = Q̇<sub>e</sub> / q<sub>e</sub> = 6.50 / 96.67 | **0.06724 kg/s** |
| Compressor power | Ẇ<sub>c</sub> = ṁ(h<sub>2</sub> − h<sub>1</sub>) = 0.06724 × 29.42 | **1.98 kW** |
| Cooling COP | COP<sub>R</sub> = Q̇<sub>e</sub> / Ẇ<sub>c</sub> = 6.50 / 1.98 | **3.29** |
| Condenser heat rejection | Q̇<sub>c</sub> = Q̇<sub>e</sub> + Ẇ<sub>c</sub> = 6.50 + 1.98 | **8.48 kW** |
| Compressor inlet volume flow | V̇<sub>1</sub> = ṁv<sub>1</sub> = 0.06724 × 0.048235 | **0.003243 m³/s = 11.68 m³/h** |

## Part D: Evaluating the Conversion

### Comparison table

| Quantity | R-134a | R-1234yf | Change |
|---|---|---|---|
| Evaporator pressure (bar abs) | 3.626 | 3.731 | +2.9% |
| Condenser pressure (bar abs) | 13.189 | 13.023 | −1.3% |
| Compressor pressure ratio | 3.64 | 3.49 | −4.1% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.2% |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.06724 | **+33.6%** |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.94 | *different reference state, don't compare* |
| Compressor power (kW) | 1.79 | 1.98 | **+10.5%** |
| Cooling COP | 3.63 | 3.29 | **−9.5%** |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.3% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.68 | **+14.6%** |

*Absolute enthalpies can't be compared between the two refrigerants because their tables use different reference states. Only enthalpy **differences** (q<sub>e</sub>, h<sub>2</sub> − h<sub>1</sub>) mean anything across refrigerants.*

### Answers

1. **Mass flow rate rises by 33.6%.** Each kilogram of R-1234yf absorbs about 25% less heat in the evaporator (96.67 vs 129.20 kJ/kg), so more mass has to circulate to give the same 6.50 kW.
2. **Compressor inlet volume flow rises by 14.6%.** This is less than the mass flow increase because R-1234yf vapor at the evaporator is denser (v<sub>1</sub> = 0.0482 vs 0.0563 m³/kg), which partly cancels the extra mass.
3. **Displacement must increase by about 15%.** With the same speed and volumetric efficiency, V̇<sub>1</sub> = η<sub>v</sub>V<sub>d</sub>N gives V<sub>d,yf</sub> / V<sub>d,134a</sub> = V̇<sub>1,yf</sub> / V̇<sub>1,134a</sub> = 11.68 / 10.19 = **1.146**. The alternative is to keep the same compressor and run it about 15% faster.
4. **Compressor power rises by 10.5%** (1.79 → 1.98 kW). The specific work is actually lower (29.4 vs 35.6 kJ/kg), but the 33.6% higher mass flow outweighs it.
5. **COP falls by 9.5%** (3.63 → 3.29). The car uses roughly 10% more compressor power, and so more engine load or battery energy, for the same cooling.
6. **Condenser heat rejection rises by 2.3%** (8.29 → 8.48 kW), because it has to reject the extra compressor work as well. The existing condenser is probably close enough, but it has less margin on hot days.
7. **Pressures barely change.** The evaporator pressure goes up 2.9% and the condenser pressure goes down 1.3%, so the pressure ratio drops 4.1%. The existing hoses, seals and pressure ratings are fine as they are.
8. **Why change the compressor and expansion valve?** The pressures are almost the same, but the **flow rates are not**. The compressor has to move about 15% more vapor volume to give the same cooling, so it needs more displacement or more speed. The expansion valve has to pass about 34% more mass flow, at a different liquid density and a different pressure-enthalpy behaviour. A valve sized and calibrated for R-134a would under-feed the evaporator, so its orifice or its thermostatic-valve setting has to be re-matched to R-1234yf. The lower COP also means slightly higher compressor load and condenser duty.

## Takeaway

R-1234yf is close to a drop-in replacement **on pressure**, but not **on flow**. Keeping the same cooling at the same temperatures needs about 34% more refrigerant mass flow and about 15% more compressor displacement, and it costs about 10% in efficiency. In exchange, the refrigerant's 100-year global-warming potential drops from about 1,300 to below 1 (IPCC AR5 values).

## Limitations

This is a simplified, idealised comparison. Real automotive systems have pressure drops, suction superheat, liquid subcooling, compressor maps, variable compressor speed and heat-exchanger approach temperatures. Holding the condenser temperature fixed also isolates the effect of the refrigerant itself; in a real car it depends on the ambient temperature and the airflow. The state-2 temperature uses the 13 bar table as a stand-in for 13.023 bar, which changes T<sub>2</sub> by much less than 0.1 °C.

## Sources

- MAE 2210 Homework 11 assignment and R-134a baseline (Fall 2026).
- R-1234yf saturation properties: 2025 ASHRAE Handbook—Fundamentals (SI), course spreadsheet.
- R-1234yf superheated-vapor properties: Chemours Opteon™ YF tables, course spreadsheet.
- GWP values: IPCC Fifth Assessment Report (AR5), 100-year horizon.
