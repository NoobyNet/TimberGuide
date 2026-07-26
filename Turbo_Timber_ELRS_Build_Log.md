# E-Flite Turbo Timber Evolution 1.5m & MATEKSYS F405-Wing-V2 Build Log

This document contains the step-by-step technical log for transitioning an E-flite Turbo Timber Evolution 1.5m aircraft to an open-source architecture using a MATEKSYS F405-WING-V2 Flight Controller, a RadioMaster RP3 V2 ExpressLRS 2.4GHz Diversity Receiver, and a RadioMaster Boxer Crush transmitter.

---

## 1. Initial Assessment: The Servo Meltdown Diagnosis

### Symptom:
Both aileron servos died simultaneously upon initial configuration with a standard PWM receiver (RadioMaster ER6) without hardware modifications or crashes.

### Root-Cause Failure Analysis:
*   **ExpressLRS Channel 5 (AUX1) Rule:** ELRS permanently reserves Channel 5 as a low-latency, binary (2-position) digital "Arm" switch. It cannot pass a smooth, multi-position analog servo signal.
*   **Mechanical Over-Travel:** When the aircraft's flap servos were connected to physical Pin 5 processing a raw CH5 signal, arming the transmitter caused the flap servos to instantly lock past their mechanical endpoints.
*   **Shared Wing Bus Bottleneck:** The Turbo Timber 1.5m utilizes a single multi-pin locking block inside the fuselage wing saddle. The positive (VCC) and ground (GND) lines for both left/right flaps and left/right ailerons are shared on a common internal bus block.
*   **Thermal Meltdown:** The continuous high-current draw (>1.5A per servo) from the stalled flap servos caused severe thermal overload across this shared power rail. This melted adjacent signal wire insulation and introduced destructive current loops, destroying the adjacent aileron servo boards.
*   **System Integrity Check:** The receiver still binds and the elevator/rudder tail surfaces operate flawlessly. This confirms the ESC's internal Battery Eliminator Circuit (BEC) successfully survived the stall and did not leak high battery voltage into the main power rail.

---

## 2. Aftermarket Servo Replacement Configuration

### Selected Hardware:
*   **Model:** Miuxei 9G MG90S Metal-Geared Servos.
*   **Advantages:** Far higher durability against stripping under STOL flight loads compared to factory plastic gears. Operating limits are perfectly rated between 4.8V and 6.0V.

### Physical Installation Sequence:
1.  **Spline Orientation:** Symmetrically align the output splines to face the same direction as the stock servos.
2.  **Harness Routing:** Bypass the factory dual-aileron Y-harness entirely to run independent lines.
3.  **Linkage Clearance:** Ensure the plastic horn moves cleanly through full deflection inside the molded foam wing pocket without physical rubbing.

---

## 3. The Power System Upgrade: Battery Connector Redesign

### Current Setup:
*   **Battery:** Zeee 4S LiPo (3300mAh, 14.8V, 100C Soft Pack with T-Plug/Deans).
*   **ESC Connection:** Female XT60 connector.
*   **Current Bridge:** "Fly RC" wireless T-Plug to XT60 adapter block.

### Operational Risks of the Adapter Block:
1.  **Current Bottleneck:** The Turbo Timber’s BL10 800Kv motor and Avian ESC pull roughly 50A to 55A at full throttle on 4S. While native XT60 plugs handle 60A continuous, standard T-plugs are limited to 40A-50A, and cheap adapters present thin internal solder junctions that choke high-current bursts.
2.  **Voltage Sag & Thermal Failures:** Every physical adapter interface doubles contact resistance. Under heavy current loads, resistance generates localized heat that can soften internal solder joints, causing a catastrophic mid-air power blackout.
3.  **Hatch Clearances:** Stiff wireless adapter blocks add roughly an inch of unyielding length to battery wires, putting unnecessary structural stress on internal ESC leads inside a compact canopy hatch.

### Professional Soldering Protocol (Direct Male XT60 Retrofit):
*   **Thermal Parameters:** Set soldering iron temperature between **380°C and 400°C (715°F to 750°F)** to flow solder through thick 12AWG/14AWG copper leads within a clean 3-4 second window.
*   **Isolation Protocol (Mandatory Safety Steps):**
    1.  **Cut ONLY one wire at a time.** Never cut the red and black lines together to prevent a dead-short across tool blades.
    2.  Cut the RED (Positive) wire first, strip 5mm, slide a heat shrink tube down the line, and apply paste flux.
    3.  Pre-tin both the bare copper battery strands and the new XT60 male pigtail cup using 60/40 rosin-core solder.
    4.  Fuse the overlapping tinned wires using a clean iron tip with a tiny "bridge drop" of solder for instantaneous heat transfer. Ensure a shiny, smooth weld joint finishes cooling.
    5.  Slide the heat shrink over the bare junction and shrink it completely **before** cutting or touching the BLACK (Negative) wire to repeat the sequence.

---

## 4. Open-Source Component Retrofit: MATEKSYS F405-Wing-V2 & RP3 V2

The aircraft is upgraded from its original configuration to run on an open flight management platform utilizing a **MATEKSYS F405-WING-V2 Flight Controller** and a **RadioMaster RP3 V2 ExpressLRS 2.4GHz Diversity Nano Receiver**.

### Hardware Pin Interconnect Protocol (CRSF Serial Protocol):
The receiver completely bypasses standard independent PWM channels, running data down a single 4-wire serial bus soldered straight to the flight controller's **UART2** cluster.

```
       RADIOMASTER RP3 NANO RX                    MATEKSYS F405-WING-V2
         (Diversity Receiver)                      (Top-Side Serial Pads)
         +------------------+                       +-------------------+

         |   [U.FL #1]      |                       |    [ UART 2 ]     |
         |   [U.FL #2]      |                       |   TX2  RX2  5V G  |
         |  R   T  5V  GND  |                       |    |    |   |  |  |
         +--+---+---+---+---+--+                    +----+----+---+--+--+

            |   |   |   |                                |    |   |  |
            |   |   +---+--------------------------------+----+---+  |
            |   +-------+--------------------------------+----+------+
            +-----------+--------------------------------+    |

                        |                                     |
                        +-------------------------------------+
```
*   **RP3 GND Pin** → **F405 Pad G** (Common Ground Path)
*   **RP3 5V Pin** → **F405 Pad 5V** (Regulated 2A Power Rail)
*   **RP3 TX Pin** → **F405 Pad RX2** (Data Downlink Serial Stream)
*   **RP3 RX Pin** → **F405 Pad TX2** (Data Uplink Stick Matrix)

### Core Board Preparation & Modification:
*   **Vx Servo Power Rail Bridge:** On the back side of the F405 board, you must completely bridge the **Vx2** and **Vx** copper pads using a bubble of solder. This connects the internal 5A adjustable voltage regulator to output pins **S5 through S9**, which power your heavy-duty flap, elevator, and rudder surfaces.

### Servo Mapping Layout (FC Rails S1–S7):
All control lines plug directly into the dedicated PWM rails on the flight controller:
*   **S1 Pin:** Avian Main Motor ESC (Throttle Line)
*   **S2 Pin:** *Unused / Open*
*   **S3 Pin:** **Right Aileron Servo** (`MG90S` Metal Gear)
*   **S4 Pin:** **Left Aileron Servo** (`MG90S` Metal Gear)
*   **S5 Pin:** Main Elevator Servo
*   **S6 Pin:** Main Rudder Servo
*   **S7 Pin:** Factory Flaps Y-Harness (Interconnected with factory wing navigation and strobe LEDs)

---

## 5. Software & Interface Configurations

### macOS Connection & Permissions Troubleshooting:
If your Mac fails to establish communication with the flight controller over USB-C:
1.  **Accessory Connection Clearance:** Go to *System Settings > Privacy & Security > Security*. Locate *"Allow accessories to connect"* and set it to **Always**.
2.  **App Quarantine Override:** Open the macOS Terminal app and run:
    `sudo xattr -rd com.apple.quarantine /Applications/iNav\ Configurator.app`
3.  **Hardware Terminal Probe:** Run `ls /dev/cu.usb*` to ensure a serial path (e.g., `/dev/cu.usbmodemXXXX`) prints cleanly.
4.  **The Hidden Flasher Menu:** In current versions of INAV Configurator, the **Firmware Flasher** is accessible strictly from the bottom-left corner of the initial splash welcome screen *before* clicking connect.
5.  **Forcing DFU Recovery Mode:** Unplug USB-C, press and hold the physical **BOOT button** on the board, insert the cable, and release the button. The top-right dropdown will register **DFU**, unlocking firmware installation.

### INAV Initialization Settings:
1.  **Firmware Target:** **`MATEKF405SE`**. Turn on *Full Chip Erase*.
2.  **Ports Configurations:** Turn **ON** the *Serial RX* toggle on the **UART2** line. Disable all `Softserial` options.
3.  **Receiver Parameters:** Select *Receiver Type* as `Serial (via UART)` and choose `CRSF` as the active provider.
4.  **Mixer Selection:** Select fixed-wing geometry: **`Airplane with Dual Ailerons and Flaps`**. This maps the incoming rollout channel dynamically across outputs **S3** and **S4**.
5.  **Sensor Scale Calibrations:** Input target scales under the Configuration tab:
    *   *Battery Voltage Divider Scale:* `1100`
    *   *Amperage Current Scale:* `150`

### Radio Transmitter Mapping (EdgeTX Mixer Setup):
When using a flight controller, **EdgeTX travel limits, mixes, and direction settings must be completely disabled on your radio**. The flight controller behaves as the central brain.
*   **CH1:** Roll (Aileron stick at 100%)
*   **CH2:** Pitch (Elevator stick at 100%)
*   **CH3:** Throttle (Throttle stick at 100%)
*   **CH4:** Yaw (Rudder stick at 100%)
*   **CH5 (AUX 1):** ARM Switch (Mandatory 2-position safety lock to enable/disable the board)
*   **CH6 (AUX 2):** Flaps Control Toggle (3-position switch)
*   **CH7 (AUX 3):** Flight Stabilization Mode Switch (Manual vs. Gyro Stabilized)

---

## 6. Symmetrical Control Surface Calibration (EdgeTX Travel Limits)

### The Role of Travel Limits in EdgeTX:
Configured on your radio's **OUTPUTS** screen, Travel Limits act as absolute hardware safety walls. They restrict the signal pulse bounds so that no mix, trim, or stick movement can strain control rods or stall servos. This protects your new `MG90S` servos from over-traveling and burning your power harness again.

### Step-by-Step Calibration Protocol (For Independent Channels):
1.  **Identify Targets:** Access the **OUTPUTS** screen on your Boxer radio. Navigate to your independent tracking lines.
2.  **Right Aileron Tuning:** Highlight the right channel line. Deflect and hold your right stick fully to the **left**. Adjust the **Min** percentage downward until the surface drops smoothly without pushrod flexing or servo buzzing. Hold the stick fully to the **right**, and alter the **Max** percentage to establish a clean upward stroke.
3.  **Left Aileron Tuning:** Highlight the left channel line. Hold your stick completely to the **left**. Adjust the **Min** percentage until the upward-traveling surface reaches peak deflection without binding the nylon hinges. Hold the stick fully to the **right** to balance the downward **Max** boundary.
4.  **Direction Management:** If an aileron tracks backward during physical stick movements, highlight its **Direction** field on the same page and toggle it from `---` to `INV` (Inverted).

---

## 7. Operational Workflow & Structural Assembly Order

To prevent cutting lines too short or generating assembly errors, execute your build steps in this exact order:

### Step 1: Structural Center of Gravity (CG) Mockup (Done First)
*   **The Factory Specification:** Mark a line exactly **60mm (2.4 inches)** back from the leading edge of the wing root where it interfaces with the fuselage canopy.
*   **The Mockup Setup:** Fully assemble the wings, cowl, and propeller. Place your Zeee 4S battery inside the tray. Place your loose F405 board and RP3 receiver inside the bay roughly where they fit.
*   **The Balancing Act:** Flip the entire airplane completely **upside down** and place your index fingers under your 60mm marks. Slide your heavy battery forward or backward until the fuselage balances level or slightly nose-down. Mark this battery spot on your tray. This shows you exactly how much space is left to measure your receiver wires.

### Step 2: Bench Soldering & Firmware Initialization
*   Take the FC and receiver back out to your bench.
*   Solder the back **Vx/Vx2** servo rails together.
*   Flash **`MATEKF405SE`** onto the board via your Mac.
*   Measure your receiver placement distance and solder the 4-wire harness directly from the RP3 to **UART2** (leaving a 1-2 inch extra slack "service loop").

### Step 3: Loose Servo Centering Protocol
*   Keep your new `MG90S` wing servos loose on the bench—do **not** glue or secure them into the wings yet. Remove all plastic arms.
*   **Remove the motor propeller completely for safety.**
*   Connect the F405 board to your Mac over USB-C, turn on your Boxer radio, and connect your 4S LiPo flight battery to activate the main Vx rail BEC.
*   The board instantly transmits a neutral **1500µs midpoint signal**. While the servos are actively powered and fighting resistance, press your plastic servo arms onto the splines at a clean **90-degree angle** and screw them down.

### Step 4: Final Airframe Integration
*   Mount the centered, assembled servos into the foam wing slots and hook up the mechanical linkages until the surfaces rest flush.
*   Route all your wires through your custom 3D-printed PETG internal brackets.
*   Secure the flight controller firmly along the true central centerline longitudinal axis of the fuselage structure.
*   Assemble the airframe completely and execute your **Final Pre-Flight CG Check** to verify that your fixed component brackets did not shift your target 60mm balance line.

---

## 8. Video Systems & Goggles N3 Integration Analysis

### Video Transmitter Options:
*   **Compatible Architecture:** Because you own **DJI Goggles N3**, you are restricted to using the **DJI O4 Air Unit** (or O4 Air Unit Pro). The N3 goggles run the O4 radio frequency transmission profile and are generally incompatible with older O3 units, Vista/Link units, or Walksnail/Analog systems.
*   **Digital Data Integration:** Solder the DJI O4 data line directly to **UART1** on the flight controller (**O4 TX → F405 RX1** and **O4 RX → F405 TX1**) to relay live INAV OSD telemetric instruments onto your screen.

### Critical Power Safety Constraint:
*   **The Risk:** Do **not** solder the DJI Air Unit's power positive wire directly to raw battery pads. When cycling the throttle on a high-current 4S system, inductive motor loops create high-voltage surges that easily burn out digital video boards.
*   **The Isolation Fix:** Solder the DJI power lines directly to the filtered, regulated **9V** (or **12V**) BEC pad cluster located on the F405 board, isolating the camera ecosystem from battery voltage spikes.

### Ground Display and Independent Recording Profiles:
*   **Clean 4K Onboard Mastering:** The DJI O4 Air Unit records immaculate 4K/60fps flight video directly onto an internal micro SD card on the plane, free of radio signal line interference or OSD overlays.
*   **Goggles Recording (DVR):** Your Goggles N3 record the received 1080p stream down onto their own SD slot, which preserves any line signal static or OSD layouts.
*   **External Screen Broadcast (Mask-Free Viewing):** Because the Goggles N3 lack an HDMI output port, you can view the live feed without wearing the mask by running a USB-C data wire from the goggles directly to a smartphone or tablet running the **DJI Fly App**. This displays a live flight monitor feed for bench testing or spectators.

---

## 9. Future Configuration Upgrades Under Evaluation

### Aileron Differential Profile
*   **What it does:** Configures the mixer so that during a banking maneuver, the upward-moving aileron deflects farther than the downward-moving surface.
*   **Pros:** Counteracts adverse yaw, keeping the airplane tracking tightly through axial rolls without tail slipping.
*   **Cons:** Drops absolute maximum roll velocities slightly at extreme stick limits.
*   *Posed Consideration:* **Would you like to configure Aileron Differential to prevent adverse yaw during turns?**

### Full-Wing Symmetrical Flaperons
*   **What it does:** Mixes your independent S3 and S4 channels to droop down in synchronization with your main S7 flaps when deploying a 3-position toggle switch.
*   **Pros:** Creates a massive continuous lifting profile across the whole wing surface, shortening the aircraft’s landing approach tracking footprint.
*   **Cons:** Substantially decreases raw rolling maneuverability and increases vulnerability to low-speed tip stalls in turbulent crosswinds.
*   *Posed Consideration:* **Do you want to set up Flaperons so your independent ailerons can drop together with your main flaps?**

### Avian ESC Thrust Reversal Mix
*   **What it does:** Assigns a specialized transmitter toggle switch to digitally command the motor to reverse its rotational direction via the ESC line.
*   **Pros:** Operates as a highly aggressive ground air-brake upon touchdown, dropping rollout distance to zero for extreme STOL operations.
*   **Cons:** Induces instant spike-current loads across your ESC wiring and can crash the airframe if accidentally engaged while airborne.
*   *Posed Consideration:* **Would you like help remapping your layout to support reverse thrust switching on your receiver profile?**
