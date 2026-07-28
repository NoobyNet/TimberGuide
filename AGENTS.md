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
*   **Firmware**: INAV **9.1.1** (this build's pinned version; minimum 7.1 — do **not** use 6.x/7.0, which fail to detect the V2's ICM42688-P gyro + DPS310 baro). Target: `MATEKF405SE` (unchanged for 9.x). In CLI `status`, the ICM42688-P reads as `ICM42605` (shared driver) — normal.
*   **Sensors**: Built-in ICM42688-P 6-axis gyro/accelerometer, DPS310 barometer, and 220A current sensor.
*   **Sensor Scales**: current scale = **150** (MATEK-confirmed; V2 current sensor = 0.25mR shunt, 100A continuous / 220A peak — not the original F405-WING's 317); battery voltage divider = **1100** (INAV `MATEKF405SE` target default — trim against a known voltage).
*   **Battery/ESC power pads**: silkscreen **`+` / `−`** (marked `BAT/ESC`), input **9–30V DC (3–6S LiPo)**. *(Source: MATEK official pinout.)*
*   **Power Hub**: Manages internal BECs (5V for electronics, 9V for FPV, and variable 5A `Vx` rail for servos).

## 2. RF Communication & Telemetry (The Datalink)
**RadioMaster RP3 V2 ExpressLRS 2.4GHz Diversity Receiver**
*   **Role**: Handles high-speed, low-latency control inputs and transmits telemetry (battery voltage, GPS coordinates, sensors) back to the ground.
*   **Protocol**: CRSF (Crossfire Serial Protocol), ExpressLRS v3.
*   **Interface**: Hardwired to **UART2**. Crosses: RP3 **T → FC RX2**, RP3 **R → FC TX2**, 5V→5V, GND→G. **SoftSerial on the TX2 pad must be disabled in INAV** or CRSF misbehaves.
*   **Redundancy**: Dual-antenna diversity (U.FL) — position the two antennas apart, away from metal/carbon/power leads.

## 3. Power Delivery & Propulsion (The Muscle)
**Spektrum Avian 60A Brushless Smart ESC (SPMXAE1060, 3S–6S) & BL10 800Kv Motor (14-pole, EFLM17552)**
*   **Role**: Translates INAV's 1000–2000µs throttle PWM into three-phase rotational power. **No reverse thrust** — the Avian's stick-programmable parameters have no reverse/3D mode (Brake Type is only Disabled/Normal/Proportional). For a shorter rollout use **Proportional brake** (works over plain PWM). Telemetry pole count = **14**.
*   **Amperage/Connector (RESOLVED — airframe manual p.3)**: **Avian 60A (SPMXAE1060), 3S–6S**; stock IC3 removed — **power leads soldered directly to the FC BAT/ESC pads** (the build's only XT60 is the battery ↔ FC pigtail). (An earlier note said "80A" — wrong; go by the `SPMXAE1060` case label.) Build log measured ~50–55A full-throttle, near the 60A continuous rating — mind current headroom; no wiring/config change (ESC BEC disconnected).
*   **Battery**: Zeee 4S 3300mAh 100C LiPo on a **female XT60**. Plugs into a **male-XT60 power pigtail soldered to the FC's `+`/`−` (BAT/ESC) pads.**
*   **Power path (FC is the hub)**: battery (female XT60) → male-XT60 pigtail → **FC BAT/ESC pads** → **ESC power leads soldered directly to the pads**. The ESC leg runs through the FC's 0.25mR shunt, so the FC current sensor measures motor current (the FC's own BEC draw taps at BAT+ and isn't included). Do NOT run the battery straight to the ESC.
*   **Signal Interface**: ESC **throttle signal + ground only → FC S1**; **the ESC's red BEC wire (6V+) is left disconnected** so it cannot back-feed the Vx rail / 6V-max MG90S. Motor: 3 wires any order; swap any two to reverse spin.

## 4. Control Surface Actuators (The Limbs)
**Miuxei MG90S & Factory Servos**
*   **Role**: Actuate physical control surfaces based on mixed signals from the flight controller's gyro and pilot inputs.
*   **Ailerons (Left/Right)**: 2x Upgraded **Miuxei MG90S Metal-Gear Servos** (Connected to **S3** & **S4**). 
    *   *Upgrade Rationale*: Replaced factory plastic-gear servos after a thermal meltdown caused by a shared wing bus overload. Upgraded metal gears reliably withstand extreme STOL aerodynamic loads.
    *   *Wiring*: Bypassed the factory Y-harness to run independent control lines, enabling advanced INAV mixing like Aileron Differential and Flaperons.
*   **Elevator & Rudder**: Factory Spektrum SPMSA370 9g metal-gear digital servos (Connected to **S5** & **S6**).
*   **Flaps**: Factory SPMSA370 servos on a Y-Harness (Connected to **S7**).
*   **Operating Voltage**: All servos run off the `Vx` rail set to **6.0V** (committed value for this build; MG90S and SPMSA370 both rated to 6.0V — MG90S datasheet 4.8–6.0V; **never 7.2V**). S3/S4 are on the Vx rail by default; **S5–S9 require the `Vx2`→`Vx` bridge**. ⚠️ VERIFY: with Vx live (prop off), S3/S4 `+` pads read 6.0V.

## 5. Visual Intelligence (The Eyes)
**DJI O4 Air Unit**
*   **Role**: Captures onboard 4K video and transmits a low-latency 1080p digital FPV feed to the pilot.
*   **Interface**: Wired to FC **UART1** (MSP DisplayPort) for INAV OSD. 3-in-1 cable: Red=VCC, Black=GND(pwr), **Grey (O4 TX) → FC RX1**, **White (O4 RX) → FC TX1**, Brown=GND(sig), **Yellow SBUS = UNUSED (insulate)** — RC comes from ELRS, not the O4.
*   **Power**: Isolated from battery voltage spikes by running off the FC's dedicated video BEC (never raw VBAT). This BEC is **9V by default; bridging the pad labeled `12V` selects 12V — leave `12V` OPEN for 9V.** O4 input range 3.7–13.2V; needs ≥10W (Matek 9V/2A = 18W).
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
*   **Protocol**: UBLOX (115200 Baud Rate), M10 chip, 10Hz. **GPS-only — NO magnetometer/compass**, so there is NO compass/I2C wiring.
*   **Interface**: Wired to **UART3**. GPS **TX → FC RX3**, GPS **RX → FC TX3**, 5V→5V, GND→G. Mount antenna facing up, away from power leads.
*   **Power**: 5V rail (powered by the FC 5V BEC).
