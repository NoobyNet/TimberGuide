# Turbo Timber Component Map (AGENTS)

This document maps out the autonomous and physical "agents" (components and subsystems) operating within the E-Flite Turbo Timber Evolution 1.5m aircraft ecosystem. 

Each component acts as a specialized node handling a specific domain of the aircraft's flight, communication, or power management.

---

## 0. The Airframe (The Vessel)
**E-Flite Turbo Timber Evolution 1.5m**
*   **Role**: The primary physical structure providing aerodynamic lift, housing all electronic subsystems, and facilitating Short Takeoff and Landing (STOL) operations.
*   **Characteristics**: High-wing EPO foam construct, slotted flaps, oversized tundra tires, and factory navigation/landing LED lighting.

## 1. Central Flight Controller (The Brain)
**MATEKSYS F405-WING-V2**
*   **Role**: The primary processing unit managing flight stabilization, navigation, sensor data, and signal mixing.
*   **Firmware**: INAV 7.x/8.x (Target: `MATEKF405SE`).
*   **Sensors**: Built-in 6-axis gyro/accelerometer, barometer, and 220A current sensor.
*   **Power Hub**: Manages internal BECs (5V for electronics, 9V for FPV, and variable 5A `Vx` rail for servos).

## 2. RF Communication & Telemetry (The Datalink)
**RadioMaster RP3 V2 ExpressLRS 2.4GHz Diversity Receiver**
*   **Role**: Handles high-speed, low-latency control inputs and transmits telemetry (battery voltage, GPS coordinates, sensors) back to the ground.
*   **Protocol**: CRSF (Crossfire Serial Protocol).
*   **Interface**: Hardwired to the Flight Controller's **UART2** (TX2 / RX2).
*   **Redundancy**: Dual-antenna diversity (U.FL) for robust signal penetration.

## 3. Power Delivery & Propulsion (The Muscle)
**Spektrum Avian 80A Smart ESC & BL10 800Kv Motor**
*   **Role**: Translates digital throttle signals into three-phase rotational power and provides reverse-thrust braking capabilities.
*   **Battery**: Zeee 4S 3300mAh 100C LiPo (with upgraded Male XT60 connector).
*   **Interface**: Connected to FC output pin **S1**.

## 4. Control Surface Actuators (The Limbs)
**Miuxei MG90S & Factory Servos**
*   **Role**: Actuate physical control surfaces based on mixed signals from the flight controller's gyro and pilot inputs.
*   **Ailerons (Left/Right)**: 2x Upgraded **Miuxei MG90S Metal-Gear Servos** (Connected to **S3** & **S4**). 
    *   *Upgrade Rationale*: Replaced factory plastic-gear servos after a thermal meltdown caused by a shared wing bus overload. Upgraded metal gears reliably withstand extreme STOL aerodynamic loads.
    *   *Wiring*: Bypassed the factory Y-harness to run independent control lines, enabling advanced INAV mixing like Aileron Differential and Flaperons.
*   **Elevator & Rudder**: Factory 9g servos (Connected to **S5** & **S6**).
*   **Flaps**: Factory servos on a Y-Harness (Connected to **S7**).
*   **Operating Voltage**: All servos run off the bridged `Vx` rail set to **5.0V** (or up to 6.0V if explicitly supported by all factory servos).

## 5. Visual Intelligence (The Eyes)
**DJI O4 Air Unit**
*   **Role**: Captures onboard 4K video and transmits a low-latency 1080p digital FPV feed to the pilot.
*   **Interface**: Wired to FC **UART1** for INAV MSP Canvas Mode OSD (On-Screen Display).
*   **Power**: Isolated from battery voltage spikes by running off the FC's filtered **9V BEC**.
*   **Ground Station**: DJI Goggles N3.

## 6. Pilot Interface (The Commander)
**RadioMaster Boxer Transmitter**
*   **Role**: The ground-control station sending pilot intent to the aircraft.
*   **OS**: EdgeTX.
*   **RF Module**: Internal ExpressLRS 2.4GHz module (running at 250Hz packet rate).
*   **Configuration**: Sends raw, 100% unmixed 4-channel stick data, relying on the MATEKSYS FC to handle all complex mixing (like aileron differential and flaperons). CH5 is reserved strictly as the binary ARM switch.

## 7. Navigation & Positioning (The Navigator)
**HGLRC Mini M100 GPS Module**
*   **Role**: Provides satellite positioning, ground speed, and altitude data enabling autonomous INAV flight modes like Return-to-Home (RTH), Loiter, and Cruise.
*   **Protocol**: UBLOX (115200 Baud Rate).
*   **Interface**: Wired to a free serial port (e.g., **UART3**). GPS TX crosses to FC RX3, and GPS RX crosses to FC TX3.
*   **Power**: 5V rail (powered by the FC 5V BEC).
