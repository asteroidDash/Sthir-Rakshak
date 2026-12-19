# Claims and validation register

This register separates statements made in proposal/pitch material from evidence actually present in the uploaded files. It should be updated whenever new calculations, simulations or tests become available.

| Topic | What the supplied material says | Evidence available in this upload | Status / action |
|---|---|---|---|
| Supported mass | Earlier SIH submission says a dialysis machine has a standard weight of 160 kg; final deck says estimated weight of 250 kg. | Two different values in two presentations. No machine model or load calculation. | **Unresolved.** State the design load basis, include accessories/fluids and dynamic allowance, and identify the machine model. |
| LRB damping | Abstract and final deck state damping above 15%, compared with 5% for conventional rubber bearings. | Assertion only; no hysteresis loop, test method, definition or manufacturer data. | **Unverified.** Define damping ratio/parameter and test or source it. |
| Shear modulus | Final deck states 0.4–1.4 MPa. | Presentation text only. | **Unverified.** Add material datasheet and design temperature/strain basis. |
| Temperature range | Final deck states -25 °C to +60 °C. | Presentation text only. | **Unverified.** Cite supplier qualification or test data. |
| Seismic intensity | Final deck says “Zone VIII+”. | No referenced scale or design spectrum accompanies the statement. | **Ambiguous.** Define the intensity/zoning system and the actual design basis. |
| Vibration reduction | Video pitch script claims up to 85% reduction in vibration transmission. | No test protocol, response plot, input record or calculation was supplied. | **Unverified.** Do not quote as achieved performance until measured or simulated with a traceable method. |
| Sensor thresholds | Final deck gives green <196 mm/s², yellow 196–785 mm/s² and red >785 mm/s². | Slide graphic only; no calibration, filtering or threshold derivation. | **Draft only.** Define whether thresholds use peak, RMS or filtered acceleration and validate false-alarm/missed-event behaviour. |
| ROI / payback | Final deck shows average scenario 134.4% ROI and 7.4-year payback; Zone V 516.2% ROI and 1.9-year payback; Zone III -64.0% ROI. | Chart values only; no cost model, assumptions, market evidence or calculations. | **Unverified.** Publish only with a transparent spreadsheet and sensitivity analysis. |
| Treatment continuity | Proposal and pitch describe uninterrupted dialysis / immediate deployment. | No clinical test, hospital pilot, utility-resilience design or certification evidence. | **Intended outcome, not demonstrated.** Limit claims to the design objective. |
| Multi-axis / omnidirectional motion | Final deck describes multi-axis measurement and omnidirectional motion. | Narrative and diagrams; CAD motion constraints not yet reviewed. | **Needs geometry review.** Document permitted DOFs, stroke, stops and restoring behaviour. |
| Earthquake detection / alerts | Slides describe MPU6050, ESP32, ESP-NOW, dashboard and alarm. | Architecture diagrams only; no firmware, wiring, calibration or test logs. | **Design description only.** Upload code, circuit files and sensor test records when available. |

## Minimum evidence before presenting performance as achieved

1. **Load case:** exact equipment model, supported mass, centre of gravity, mounting method and design load combinations.
2. **Bearing properties:** geometry, rubber/steel/lead specifications, vertical stiffness, lateral stiffness, damping definition, allowable strain, displacement and temperature limits.
3. **Kinematic safety:** DOFs, guide stroke, travel stops, uplift/overturning checks, recentering, collision clearances and residual displacement.
4. **Analysis:** documented FEA/modal models, mesh and convergence checks, loads, constraints, solver settings and result files.
5. **Sensor verification:** calibration, orientation, sample rate, filtering, threshold rationale, event detection performance and communication reliability.
6. **Shake-table testing:** known input motion, synchronised base/platform measurements, multiple load cases, repeatability and documented uncertainty.
7. **Clinical and operational risk:** fluid/electrical connection management, patient/treatment safety, alarm response and biomedical engineering review.
8. **Economic case:** component costs, installation, maintenance, failure probabilities, downtime assumptions and transparent ROI/payback calculations.

## Safe wording for the portfolio

Use: “The proposal aims to reduce seismic motion transmitted to dialysis equipment using a combined isolation and monitoring concept.”

Avoid describing the values above as verified performance until the underlying evidence is added. Distinguish clearly among proposed targets, analytical predictions, simulation results and experimental measurements.
