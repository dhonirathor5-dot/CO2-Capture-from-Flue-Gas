# CO₂ Capture from Flue Gas (Aspen Plus Simulation)

Course project for **CHE213 (Prof. Himanshu Yadav)**, IIT Kanpur. Simulates post-combustion **CO₂ capture** from power-plant flue gas using reactive absorption with aqueous **Monoethanolamine (MEA)**, modeled as a closed-loop rate-based flowsheet in **Aspen Plus**.

## Objective
Design and simulate a complete absorber–stripper flowsheet to capture CO₂ from flue gas and regenerate the solvent, evaluating both technical feasibility and energy performance.

## Process Overview
- **Absorption**: Flue gas contacts lean MEA in a **20-stage packed column**, modeled with two-film theory and Onda correlations for mass transfer.
- **Thermodynamics**: Non-ideal ionic behavior of the MEA–CO₂–H₂O system handled with **electrolyte NRTL (eNRTL)** combined with a Redlich-Kwong equation of state.
- **Regeneration**: Rich MEA is thermally stripped in a reboiler-driven stripper to desorb CO₂ and fully regenerate lean solvent.
- **Heat integration**: A cross (lean/rich) heat exchanger recovers process heat to cut the reboiler energy penalty.

## Key Results
- **99.46% CO₂ capture efficiency** achieved across the 20-stage packed column, with no column flooding.
- **Reboiler duty of 21.58 kW**, corresponding to a specific energy consumption of **18.45 MJ/kg CO₂ captured**.
- Confirmed that lean/rich heat integration is essential to keep MEA-based capture energy-viable.

## Repository Contents
- `CO2_Capture_Flue_Gas_Presentation.pptx` — slide deck covering flowsheet, assumptions, and results
- `FlueGas_Treatment_Report.pdf` — supporting write-up / documentation

## Tools Used
Aspen Plus (rate-based absorber/stripper modeling, eNRTL thermodynamics), process heat integration analysis.

## Author
**Bhavishay** — B.Tech, Chemical Engineering, IIT Kanpur
[LinkedIn](https://www.linkedin.com/in/bhavishay-rathor-a68157338) · [GitHub](https://github.com/dhonirathor5-dot)
