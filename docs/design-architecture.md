# Design architecture

## A. Mechanical subsystem

### A1. Lead-rubber-bearing element

The proposal describes a laminated rubber-and-steel bearing with a lead core. The intended role is to support vertical load while providing lateral flexibility and hysteretic energy dissipation. The final SIH deck gives proposed material/performance values; these are listed separately in the claims register because the source package does not contain product datasheets or bearing characterisation tests.

### A2. Linear-guide / ball-bearing element

The presentations describe a ball-bearing linear-guide arrangement (also called SLMS in the final deck) for small motions and aftershocks. The slides use terms such as smooth or omnidirectional motion. The actual CAD and assembly must be reviewed to determine the permitted axes, guide stroke, clearances, end stops, recentering strategy and whether motion is controlled in one or two horizontal directions.

### A3. Support structure and interfaces

The mechanical approach slide mentions a steel/aluminium frame, damping materials or pads, and possible springs/dampers. The final implementation should document which elements are present in the supplied model and which were only considered in the proposal.

Important interfaces include:
- Machine mounting and restraint.
- Platform-to-floor attachment.
- Flexible electrical and fluid connections.
- Physical travel stops and guarding.
- Cleaning, corrosion and maintenance access.
- Safe containment and handling of the lead core.

## B. Monitoring and alert subsystem

### B1. Sensor node

The final deck identifies:
- MPU6050 accelerometer/gyroscope.
- ESP32 microcontroller.
- I²C communication (SDA/SCL).
- Li-ion battery supply shown in the system diagram.

### B2. Communication and nurse-station node

The proposal shows ESP-NOW peer-to-peer communication between an equipment-side sensor node and a nurse-station receiver. Visual and audible signalling (OLED/dashboard, LED and buzzer) are shown in the presentation material.

### B3. Proposed signal flow

```text
Ground / floor motion
        |
        v
Equipment isolation platform
        |
        v
MPU6050 motion sensing
        |
        v
ESP32 sensor node
  - acquire sensor data
  - apply documented filtering
  - compare with approved thresholds
        |
        v
ESP-NOW wireless alert
        |
        v
Nurse-station ESP32
        |
        v
Dashboard / LED / buzzer
```

The flow above represents the architecture shown in the proposal; it is not evidence that firmware or hardware tests have been completed. No source code or calibration file was included in the uploaded package.

## C. Safety boundary

The proposal is an equipment-protection concept. It does not, by itself, guarantee continued dialysis service during a disaster. Dialysis also depends on power, clean water, drainage, consumables, flexible connections, clinical decisions and facility-level emergency procedures. Automated shutdown or treatment-control functions should not be implemented or advertised without qualified clinical, biomedical and regulatory review.

## D. Source diagrams and files

Use the uploaded SIH presentation for the proposal diagrams and the CAD folder for the model artefacts. Add a caption and revision/date to every published technical figure. Distinguish rendered CAD views, schematic concepts, simulations and measured test results.
