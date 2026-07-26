# E-Flite Turbo Timber Evolution 1.5m — Master ELRS & MATEKSYS F405-Wing-V2 Build & Configuration Guide

This guide provides an end-to-end, strictly ordered, step-by-step procedure for building, wiring, flashing, and configuring the **E-Flite Turbo Timber Evolution 1.5m** with open-source flight hardware.

---

## Equipment Specifications

| Component | Model / Specification |
| :--- | :--- |
| **Airframe** | E-Flite Turbo Timber Evolution 1.5m STOL |
| **Flight Controller** | MATEKSYS F405-WING-V2 |
| **Receiver** | RadioMaster RP3 V2 ExpressLRS 2.4GHz Nano Diversity (CRSF) |
| **Transmitter** | RadioMaster Boxer (EdgeTX) |
| **Servos** | Miuxei MG90S Metal-Gear (Ailerons), Stock (Elevator/Rudder/Flaps) |
| **ESC** | Spektrum Avian 80A Smart ESC (BL10 800Kv Motor) |
| **Battery** | Zeee 4S 3300mAh 100C LiPo (XT60) |
| **FPV System** | DJI O4 Air Unit + DJI Goggles N3 |
| **Software Stack** | INAV 7.x/8.x (`MATEKF405SE` Target) + EdgeTX |

---

## Order of Operations Workflow Overview

```mermaid
graph TD
    A["Phase 1: Transmitter (EdgeTX & ELRS) Setup"] --> B["Phase 2: FC Hardware Preparation & Soldering"]
    B --> C["Phase 3: INAV Flashing & Serial RX Setup"]
    C --> D["Phase 4: Servo & Receiver Bench Centering"]
    D --> E["Phase 5: Power System (XT60) Soldering"]
    E --> F["Phase 6: Airframe Mechanical Installation"]
    F --> G["Phase 7: FPV System (DJI O4) Wiring"]
    G --> H["Phase 8: INAV Calibration, Modes & Mixer"]
    H --> I["Phase 9: CG Balancing & Pre-Flight Checks"]
    I --> J["Phase 10: Advanced Flight Tuning (Flaperons/Reversal)"]
```

---

## Phase 1: Radio Transmitter (RadioMaster Boxer / EdgeTX) Setup

Execute this phase **first** on your bench before connecting any battery to the plane.

### 1.1 Firmware & Lua Script Preparation
1. Ensure your RadioMaster Boxer is running **EdgeTX 2.8+**.
2. Download and place the **`ExpressLRS.lua`** script into the `SCRIPTS/TOOLS` folder on your radio's SD card.
3. Turn on the transmitter, press `SYS`, navigate to **ExpressLRS**, and set your desired **Packet Rate** (e.g., `250Hz` or `100Hz Full`) and **Telemetry Ratio** (e.g., `1:64`).

### 1.2 Model Profile Creation
1. Press `MDL` to access the Model Select screen. Create a new model named **`Turbo Timber`**.
2. Select **Internal RF** -> Mode: **`CRSF`**. Set Status to `On`.

### 1.3 Channel Order & Mixer Mapping
In EdgeTX, the flight controller acts as the mixer. Set up 100% linear control outputs on CH1–CH4, and assign switches for CH5–CH7.

| Channel | Input / Switch | Function | Range / Details |
| :--- | :--- | :--- | :--- |
| **CH1** | Aileron Stick (`Ail`) | Roll | -100% to +100% |
| **CH2** | Elevator Stick (`Ele`) | Pitch | -100% to +100% |
| **CH3** | Throttle Stick (`Thr`) | Throttle | -100% to +100% |
| **CH4** | Rudder Stick (`Rud`) | Yaw | -100% to +100% |
| **CH5 (AUX1)** | Switch `SF` (2-Pos) | **ARM Switch** | **MANDATORY ELRS ARM** (1000µs = Disarmed, 2000µs = Armed) |
| **CH6 (AUX2)** | Switch `SE` (3-Pos) | Flaps Toggle | Up = 1000µs (Up), Mid = 1500µs (Half), Down = 2000µs (Full) |
| **CH7 (AUX3)** | Switch `SA` (3-Pos) | Flight Mode | Pos 1 = Manual, Pos 2 = Angle (Stabilized), Pos 3 = Horizon |

> [!IMPORTANT]
> **ExpressLRS Channel 5 Requirement:** ExpressLRS reserves CH5 (AUX1) as a 1-bit high-priority binary Arm switch. **Never** map servos or smooth analog controls to CH5.

---

## Phase 2: Flight Controller Bench Preparation & Soldering

Perform all work in this phase on your workbench with the **MATEKSYS F405-WING-V2** unpowered and disconnected from USB and the LiPo battery. 

### 2.1 Solder the Vx Power Rail & Voltage Jumpers (Bottom of Board)

**Why are we doing this?** 
Flight controllers separate their sensitive 5V electronics (the processor, receiver, GPS) from the "dirty" high-current power needed by servos. By default, the servo pins (S3 through S9) on the F405-WING-V2 have **no power** going to them. The board has a dedicated 5 Amp BEC (Battery Eliminator Circuit) called **Vx** designed specifically for servos, but you must manually bridge copper pads to route that power to the servo rail.

1. **Locate the `Vx` and `Vx2` pads:** 
   * Turn the board over to the **bottom** side. 
   * Look directly underneath the long row of servo header pins (S1-S9). You will see two adjacent copper pads labeled **`Vx`** and **`Vx2`**. 
   * **Action:** Apply a drop of flux and melt a solder bridge across these two pads. This physically connects the output of the 5A Vx regulator into the S5-S9 pin rail (S3 and S4 are usually already on the Vx rail, but this ensures the entire block shares the 5A pool).

2. **Set the Voltage for the Vx Rail:**
   * **Why 6V?** Your Miuxei MG90S metal-gear servos are rated for 4.8V to 6.0V. Running them at 6.0V maximizes their torque and speed, which is crucial for fighting wind on large ailerons and flaps.
   * **Locating the Jumper:** Look near the `Vx / Vx2` pads on the bottom of the board. You will see a cluster of three tiny solder pads. The silkscreen might say `5V`, a middle unmarked pad, and `6V` (or `7V2` depending on the manufacturing batch of the V2 board). By default, there is a tiny factory solder bridge connecting the middle pad to `5V`.
   * **Action:** If you want 6V, you must use a soldering iron to wipe away the factory solder connecting the middle pad to `5V` (breaking the 5V connection). Then, apply a new drop of solder to bridge the middle pad to the **`6V`** pad. 
   * *Troubleshooting the Silkscreen:* If your specific board batch does not explicitly say `6V` (some only show `5V / 7.2V`), leave it on the factory `5V` default. Pushing 7.2V into MG90S servos will burn out their internal motors instantly. 5V is perfectly safe and provides excellent torque for the Turbo Timber.

### 2.2 Solder the RadioMaster RP3 Receiver to UART2 (Top of Board)

**Why are we doing this?**
The RP3 is a serial receiver, meaning it doesn't use a separate wire for every channel (like old PWM receivers). It sends all 16 channels of data down a single digital wire pair using the Crossfire (CRSF) protocol. We use **UART2** because INAV firmware defaults to looking for serial receivers on UART2.

1. **Locate UART2:**
   * Flip the board back to the **top** side (where the USB port is).
   * Look along the side edge of the board for a cluster of four pads labeled: **`TX2`**, **`RX2`**, **`5V`**, and **`G`**.

2. **Soldering the 4-Wire Harness:**
   * **`GND` (Ground):** Solder the black wire from the RP3 `GND` pad to the FC **`G`** pad. *(Why: Completes the electrical circuit).*
   * **`5V` (Power):** Solder the red wire from the RP3 `5V` pad to the FC **`5V`** pad. *(Why: On the F405-WING-V2, this specific 5V pad is powered when you plug in a USB cable, meaning you can bind your receiver without needing to plug in the dangerous LiPo battery).*
   * **`TX` (Data Downlink):** Solder the wire from the RP3 `TX` pad to the FC **`RX2`** pad. *(Why: Serial communication always crosses over. The receiver Transmits (TX) data to the flight controller's Receive (RX) port).*
   * **`RX` (Telemetry Uplink):** Solder the wire from the RP3 `RX` pad to the FC **`TX2`** pad. *(Why: The flight controller Transmits (TX) battery voltage and GPS data back up to the receiver's Receive (RX) port to send to your radio).*

> [!TIP]
> **Check Signal Crossing**: Remember that serial data lines cross. If your receiver powers on but INAV doesn't show stick movements later, the most common mistake is wiring TX to TX and RX to RX. Double-check that TX goes to RX2, and RX goes to TX2.

---

## Phase 3: INAV Firmware Flashing & Serial RX Setup

### 3.1 USB-C & DFU Recovery Mode
1. Install **INAV Configurator 7.x or 8.x** on your computer.
2. If using macOS, remove app quarantine via terminal:
   `sudo xattr -rd com.apple.quarantine /Applications/iNav\ Configurator.app`
3. Hold the physical **BOOT button** on the F405-WING-V2 board while plugging in the USB-C cable. Release the button when the top-right corner of INAV Configurator displays **DFU**.

### 3.2 Firmware Flashing
1. Click **Firmware Flasher** on the welcome screen.
2. Target: **`MATEKF405SE`**.
3. Toggle **Full Chip Erase** to `ON`.
4. Click **Load Firmware [Online]**, then **Flash Firmware**.

### 3.3 Ports & Receiver Setup
1. Reconnect to INAV in normal serial mode (`/dev/cu.usbmodemXXXX` or `COMx`).
2. Navigate to **Ports**:
   - On **UART2**, toggle **Serial RX** to `ON`. Save and Reboot.
3. Navigate to **Receiver**:
   - Receiver Type: **`Serial (via UART)`**
   - Serial Receiver Provider: **`CRSF`**
   - Click **Save and Reboot**.

### 3.4 ExpressLRS Binding & Control Verification
1. Power up the RP3 receiver (via USB or LiPo). Put the receiver in bind mode (plug/unplug 3 times rapidly, or use binding phrase).
2. Run `ExpressLRS.lua` on the Boxer radio and select **Bind**.
3. Once bound (solid green LED on RP3), open the INAV **Receiver** tab:
   - Move Boxer sticks and verify: CH1 (Roll), CH2 (Pitch), CH3 (Throttle), CH4 (Yaw) move smoothly between `1000µs` and `2000µs` with midpoints at `1500µs`.
   - Toggle Switch `SF` to verify CH5 moves between `1000µs` (Disarmed) and `2000µs` (Armed).

---

## Phase 4: Servo Mapping & Mechanical Bench Centering

### 4.1 Flight Controller PWM Pin Output Layout

```
                  F405-WING-V2 PWM OUTPUT PINS
  +----------------------------------------------------------+
  |  S1  |  S2  |  S3  |  S4  |  S5  |  S6  |  S7  |  S8  ... |
  |  ESC | Open | R_AIL| L_AIL| ELEV | RUDD | FLAP | Open     |
  +----------------------------------------------------------+
```

| Pin Pad | Component / Signal | Voltage Rail | Notes |
| :--- | :--- | :--- | :--- |
| **S1** | Avian ESC Signal (Throttle) | BEC 5V | Motor control |
| **S2** | *Unused / Open* | — | Spare output |
| **S3** | **Right Aileron Servo** | Vx (6.0V) | Independent channel |
| **S4** | **Left Aileron Servo** | Vx (6.0V) | Independent channel |
| **S5** | Main Elevator Servo | Vx (6.0V) | Tail surface |
| **S6** | Main Rudder Servo | Vx (6.0V) | Tail surface |
| **S7** | Flaps Y-Harness | Vx (6.0V) | Shared with wing navigation LEDs |

### 4.2 Servo Neutral Calibration Protocol
> [!WARNING]
> **SAFETY MANDATE**: Remove the motor propeller before connecting the flight battery for bench calibration.

1. Connect loose Miuxei MG90S servos to pins **S3** and **S4** on the FC without mounting control arms.
2. Connect the 4S LiPo battery to power the main Vx BEC. The FC outputs a neutral **1500µs** signal to all servo rails.
3. While powered, press the plastic servo horns onto the output splines at a precise **90° right angle** to the servo body, then tighten the center retaining screw.

---

## Phase 5: Power System (XT60) Retrofit

Retrofit the battery and ESC connectors to high-current Male/Female XT60 connectors to eliminate adapter bottle-necks.

### 5.1 Thermal Soldering Protocol
* **Iron Temperature**: 380°C – 400°C (715°F – 750°F).
* **Solder**: 60/40 Rosin-Core.

### 5.2 Mandatory Isolation Steps
1. **Cut ONLY one wire at a time.** Never cut RED and BLACK wires together.
2. Cut the **RED (Positive)** wire from the ESC/Battery lead.
3. Strip 5mm of insulation, slide a heat-shrink tube onto the wire, apply flux, and pre-tin the bare copper strands.
4. Pre-tin the XT60 terminal solder cup. Fuse wire and terminal cup using a 3-second thermal bridge contact.
5. Slide the heat-shrink tube over the completed solder joint and shrink it completely **before** cutting or stripping the BLACK (Negative) wire.
6. Repeat the process for the **BLACK (Negative)** wire.

---

## Phase 6: Airframe Mechanical Installation & Linkage Setup

### 6.1 Servo Mounting & Horn Clearance
1. Mount the centered MG90S servos into the molded foam wing pockets. Secure with servo tape or hot glue.
2. Connect pushrod clevices to the servo arms and control horns.
3. Verify that the plastic horn moves freely without rubbing foam pocket edges throughout full travel.

### 6.2 EdgeTX Physical Travel Limit Calibration
1. Access the **OUTPUTS** screen on your Boxer radio (`MDL` -> page through to `OUTPUTS`).
2. Highlight **CH1 (Right Aileron)** and **CH2 (Left Aileron)**.
3. Move stick to full deflection:
   - Adjust **Min** and **Max** travel percentage limits so the ailerons reach maximum intended physical travel without hinge binding or servo strain/buzzing.
4. If a control surface moves inverted relative to stick input, highlight **Direction** for that channel and toggle to `INV`.

---

## Phase 7: FPV Digital Video System (DJI O4 Air Unit + Goggles N3)

### 7.1 Wiring Interconnect Layout
Connect the DJI O4 Air Unit harness to the F405-WING-V2 top pads:

```
      DJI O4 AIR UNIT                       MATEKSYS F405-WING-V2
    +-------------------+                    +-------------------+
    | Power (Red)       |------------------->| 9V (Filtered BEC) |
    | Ground (Black)    |------------------->| G (Ground)        |
    | O4 TX (White)     |------------------->| RX1 (UART1 RX)    |
    | O4 RX (Gray)      |------------------->| TX1 (UART1 TX)    |
    +-------------------+                    +-------------------+
```

> [!CAUTION]
> **Voltage Spike Warning**: Do **NOT** solder the DJI Air Unit power line directly to raw battery (VBAT) pads. High-current ESC motor switching causes voltage spikes that can destroy the video transmitter. Connect power exclusively to the **9V / 2A filtered BEC pad**.

### 7.2 INAV OSD Configuration
1. Open INAV Configurator, go to **Ports**:
   - On **UART1**, set Peripherals to **`MSP`** (Baud rate: `115200`). Save & Reboot.
2. Go to **OSD** tab:
   - Enable **OSD Canvas Mode** (DisplayPort). Select desired flight elements (Voltage, Current, Home Direction, Altitude, RSSI).
3. In your **DJI Goggles N3**, navigate to *Settings > Display > Canvas Mode* and select **Enable**.

---

## Phase 8: INAV Mixer, Sensor Calibration & Flight Modes

### 8.1 Accelerometer 6-Axis Calibration
1. Place aircraft/FC on a level surface.
2. In INAV **Setup** tab, click **Calibrate Accelerometer**.
3. Follow the 6-position prompt (Level, On Back, Left Side, Right Side, Nose Up, Nose Down).

### 8.2 Mixer Selection
1. Go to **Mixer** tab:
2. Select Platform Type: **`Airplane`**.
3. Select Preset Geometry: **`Airplane with Dual Ailerons and Flaps`**.
4. Verify:
   - Servo 3 (Right Aileron) -> Output S3
   - Servo 4 (Left Aileron) -> Output S4
   - Servo 5 (Elevator) -> Output S5
   - Servo 6 (Rudder) -> Output S6
   - Servo 7 (Flaps) -> Output S7

### 8.3 Flight Modes Assignment
Navigate to **Modes** tab and set up switch logical ranges:

```
  CH5 (AUX1) [SF Switch]: ARM
  [--- 1000us ---]===================[ 2000us ARM ]

  CH7 (AUX3) [SA Switch]: FLIGHT MODES
  [ 1000us: MANUAL ]-----[ 1500us: ANGLE ]-----[ 2000us: HORIZON ]
```

---

## Phase 9: Center of Gravity (CG) & Pre-Flight Verification

### 9.1 CG Balance Protocol
1. Mark the factory CG target on the underside of both wings: **60mm (2.4 inches)** back from the leading edge of the wing root.
2. Install wings, canopy, prop, and flight battery into battery tray.
3. Flip the airplane **upside-down** and support it on two fingertips at the 60mm mark.
4. Adjust battery position until the fuselage balances level with a slight 1°–2° nose-down pitch.

### 9.2 Control Surface Direction & Stabilization Check
1. **Manual Mode Check**:
   - Roll stick right -> Right Aileron goes UP, Left Aileron goes DOWN.
   - Pitch stick back -> Elevator goes UP.
   - Yaw stick right -> Rudder moves RIGHT.
2. **Gyro Correction Check (ANGLE Mode)**:
   - Switch to **ANGLE Mode**, pick up plane, tilt right wing down -> Right Aileron must automatically move DOWN to correct roll.
   - Tilt nose down -> Elevator must automatically move UP to correct pitch.

---

## Phase 10: Advanced Flight Tuning Profiles

### 10.1 Aileron Differential Setup
To counteract adverse yaw during bank turns:
1. In INAV **Outputs** tab, adjust Servo 3 and Servo 4 travel limits so upward deflection is **100%** while downward deflection is restricted to **60-70%**.

### 10.2 Full-Wing Flaperons Setup
To droop ailerons in sync with flaps for maximum STOL lift:
1. In INAV **Mixer** tab, add a `Flap` input mix onto `Servo 3` and `Servo 4` with a weight of `30%`.

### 10.3 Avian ESC Thrust Reversal Switch Setup
To use motor reversal for ground air-braking:
1. Map a transmitter switch to an open channel (e.g., CH8 / AUX4).
2. Wire the Avian ESC reverse signal lead to FC pad **S8**.
3. In INAV **Outputs**, assign channel pass-through for S8 to reverse motor rotation on touchdown.
