# Sthir-Rakshak
### A seismic-stabilization concept for haemodialysis equipment

**Team:** Team Seismic  
**Competition:** Smart India Hackathon 2025  
**Problem statement:** SIH25084 — Earthquake-stabilised dialysis system for patient safety during seismic events  
**Team ID shown in final submission deck:** 58696  
**Project area:** Mechanical design, vibration isolation, sensing and embedded monitoring  
**Documentation status:** Proposal, CAD and presentation artefacts are available. The supplied files do not establish completed prototype validation or quantified test performance.

Sthir-Rakshak is a team-developed concept for reducing earthquake-related risks to haemodialysis equipment. The proposal combines a passive mechanical isolation platform with a sensor-and-alert system. Its stated aim is to reduce equipment motion and damage risk and help hospital staff respond to seismic events.

> **Evidence note:** Figures in the original proposal and pitch materials are recorded as proposal claims, not verified product performance. Refer to [Claims and validation register](docs/claims-and-validation.md) before quoting numerical performance or readiness claims.

## System concept

The supplied proposal materials describe three main elements:

1. **Lead-rubber bearing (LRB) isolation:** a layered rubber-and-steel bearing with a lead core, intended to provide vertical support and dissipate energy through hysteretic behaviour.
2. **Ball-bearing linear-guide concept:** described in the presentations as a Smart Linear Motion System (SLMS) / linear-guide rail arrangement, intended to accommodate controlled horizontal movement and respond to smaller motions or aftershocks.
3. **Monitoring and alerts:** an MPU6050 accelerometer/gyroscope connected to an ESP32 sensor node. The presentation describes I²C sensor communication and ESP-NOW wireless messaging to a nurse-station node, with visual/audible indication and an OLED-style dashboard.

The presentations also show a supporting frame, battery supply and proposed analysis/test workflow. The exact degree-of-freedom arrangement, travel limits, restoring mechanism, control logic and final bill of materials still need to be documented against the CAD and hardware.

## Engineering workflow described in the proposal

The presentation outlines the following development sequence:

1. Establish the equipment mass, vibration sensitivity, design loads and applicable seismic requirements.
2. Develop the isolation platform and mechanical arrangement in CAD.
3. Perform FEA and modal analysis for structural response and vibration behaviour.
4. Fabricate a prototype incorporating the bearing, frame and damping elements.
5. Test on a shake table and optimise the design.

The files supplied so far include CAD artefacts in IGES, SolidWorks assembly and Fusion 360 archive formats. They do **not** include a complete FEA model/result set, modal-analysis report, shake-table dataset, calibrated sensor logs or a validation report.

## Repository contents

| Path | Contents |
|---|---|
| `docs/technical-overview.md` | Problem, concept and proposed workflow |
| `docs/design-architecture.md` | Mechanical and electronics architecture |
| `docs/claims-and-validation.md` | Proposal claims, inconsistencies and evidence required |
| `docs/research-background.md` | Literature context and source references |
| `docs/source-materials.md` | Uploaded-file inventory and publication guidance |
| `design/native-cad/` | Native and neutral CAD assets (upload the supplied files here) |
| `presentations/` | SIH proposal presentation files (upload approved versions here) |
| `media/` | Project renders, figures and approved photographs |
| `test-data/` | Future test procedures and publishable measured data |

## CAD artefacts supplied

The initial source package contains:

- `Sthir-Rakshak v1.iges` — neutral CAD exchange file; the IGES header identifies millimetres as the model unit.
- `Sthir-Rakshak v1.SLDASM` — SolidWorks assembly file. Confirm that all referenced part files are available before treating the assembly as a fully portable model.
- `Sthir-Rakshak v2.f3z` — Fusion 360 archive containing multiple F3D design documents.

These source files are not yet committed to this repository. See the file-inventory guide for the intended upload locations.

## Current evidence boundary

The present archive supports describing the **problem, proposed architecture, CAD artefacts and planned workflow**. It does not yet support claims that the system has passed FEA, modal analysis, shake-table testing, medical-device safety review or hospital deployment. Any future performance statement should include its test/simulation method, input conditions, units, raw or processed data and limitations.

## Literature and context

The research material supplied with the project provides background on dialysis-service vulnerability during disasters, hospital seismic resilience and building-level base-isolation case studies. These sources are summarised with bibliographic details in [Research background](docs/research-background.md). They provide context; they do not independently validate this equipment-level design.

## Team and attribution

This is a team project developed under the name **Team Seismic**. Add individual names, roles and contributions only after confirming the exact contribution record and obtaining permission from team members.

## Publication and safety

Do not upload university nomination sheets, personal phone numbers, private email addresses, unpublished institutional material or third-party copyrighted papers. Keep source files that are not cleared for public distribution outside this public repository. This concept is not a certified medical device or a substitute for hospital emergency procedures.
