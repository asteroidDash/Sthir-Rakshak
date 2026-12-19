# Technical overview

## 1. Problem context

The Smart India Hackathon 2025 problem statement SIH25084 concerns an earthquake-stabilised dialysis system for patient safety during seismic events. The Team Seismic proposal identifies three risks: equipment damage, interruption of dialysis treatment and patient-safety consequences.

The project is concerned with a piece of critical hospital equipment rather than isolation of an entire hospital building. This distinction matters when applying the literature: building-scale base-isolation studies are useful background, but equipment-level mass, attachment, travel, utilities and medical workflow require their own analysis.

## 2. Proposed solution

Sthir-Rakshak is presented as a combined mechanical-electronic concept:

- An LRB-based isolation element for high-intensity motion and hysteretic energy dissipation.
- A ball-bearing linear-guide / Smart Linear Motion System intended to allow guided movement and address smaller motions or aftershocks.
- A sensor node using an MPU6050 and ESP32, with wireless alerts to a nurse-station node.

The concept is intended to be installed beneath or around a dialysis machine as an equipment-level platform. The precise mounting arrangement and how it interfaces with machine feet, floor anchors, tubing, cables and the operator are not fully specified in the supplied documents.

## 3. Mechanical design information in the supplied material

The presentations show or describe:

- A lead-core rubber bearing cross-section with rubber layers and steel plates.
- A ball-bearing linear-guide mechanism.
- A supporting steel/aluminium frame.
- Damping pads/materials and optional springs/dampers in the mechanical approach slide.
- A 3D assembly/model represented in Fusion 360 and supplied CAD exports.

The earlier Team Seismic submission describes a 160 kg dialysis machine. The final SIH deck gives an estimated load of 250 kg. These may represent different design assumptions, but the basis is not stated. Confirm whether the larger number is a design load including accessories, fluids and dynamic allowance, or a revised equipment mass.

## 4. Electronics concept in the final submission

The deck describes an MPU6050 multi-axis accelerometer/gyroscope connected to an ESP32 sensor node over I²C (SDA/SCL). The sensor node processes motion data and prepares a wireless alert. ESP-NOW is shown as the peer-to-peer communication method to a nurse-station receiver, with a dashboard and buzzer/LED indication.

The final deck shows three proposed acceleration bands:

- Green: below 196 mm/s²
- Yellow: 196–785 mm/s²
- Red: above 785 mm/s²

These bands are transcribed from the presentation. The source package does not include sensor calibration records, sampling and filtering settings, threshold derivation, false-alarm testing, firmware or a clinical safety case. They must therefore be treated as draft proposal thresholds, not validated alarm criteria.

## 5. Workflow proposed in the mechanical approach slide

The slide describes a sequence of:
1. Studying machine load, vibration sensitivity and seismic design requirements.
2. Designing the isolation system in SolidWorks, CATIA and Fusion 360.
3. Running FEA and modal analysis for load capacity and vibration control.
4. Fabricating a prototype with bearings, frame and damping layers.
5. Testing on a shake table and optimising the design.

This repository currently contains CAD-format files and proposal material. No complete simulation project, solver result, modal-frequency table, test procedure or shake-table measurement file was included in the upload.

## 6. Engineering questions to resolve

Before the system can be described as validated, the project record should answer:

- What machine model and total supported mass define the design load?
- What is the bearing arrangement, stiffness, damping ratio, allowable displacement and vertical capacity?
- What horizontal degrees of freedom are permitted by the linear guides?
- What prevents runaway travel, uplift, rocking, collision or residual displacement?
- How does the platform recenter after a motion event?
- How are water, drain, electrical and blood-line connections protected through the permitted displacement?
- How are sensor axes aligned, calibrated, filtered and sampled?
- What is the threshold logic, and how are false positives and missed events assessed?
- What does the system alert the nurse to do? Any machine stop or treatment-control action needs a separate medical-device and clinical risk assessment.
- How will the design be verified by analysis and controlled testing?

## 7. Suggested evidence package for the next development cycle

For reproducibility, add:
- A dimensioned general arrangement and assembly drawing.
- Component-level bearing dimensions and material certificates/datasheets.
- Load cases and hand calculations.
- FEA model, mesh and convergence notes, boundary conditions and result plots.
- Modal-analysis setup and natural-frequency results.
- Firmware source and sensor calibration procedure.
- Shake-table input records and synchronised base/platform acceleration data.
- A comparison of input and output response, displacement limits and repeatability.
- A risk register for patient, machine, fluid-line and electrical hazards.
