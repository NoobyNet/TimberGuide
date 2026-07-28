# E-Flite Turbo Timber Evolution 1.5m — Master Build, Wiring & Configuration Guide

**MATEKSYS F405-WING-V2 (INAV) + RadioMaster RP3 V2 (ExpressLRS / CRSF) + RadioMaster Boxer (EdgeTX) + DJI O4 Air Unit**

This is the definitive, start-to-finish How-To for converting a stock **E-Flite Turbo Timber Evolution 1.5m** to open-source flight hardware and reaching a *safe* maiden flight. Follow it in order. Every phase ends with a checkpoint you must pass before moving on, and most steps include a **✅ How to verify** line so you can confirm the work rather than hope.

> [!WARNING]
> **This is followed by a human working on a real aircraft.** A wrong pin, an inverted axis, a missing failsafe, or an over-volted servo can destroy hardware or crash the plane. The **propeller stays OFF** for every bench, mounting, and configuration step — it goes on only in Phase 15, at the field, after every check has passed.

### How to use this guide
- **Read a whole phase before starting it.** Gather what it needs first.
- Do the **✅ How to verify** checks as you go. If one fails, stop and fix it before continuing.
- One bench-measured item remains open — **⚠️ VERIFY #1** (the S3/S4 Vx rail reading), summarized at the end. (VERIFY #2, the ESC identity, is now **resolved** — see the end.)
- Menu names in INAV / EdgeTX / ExpressLRS drift between versions. Treat the **value** as authoritative and confirm the **path** against your installed version (INAV wiki: https://github.com/iNavFlight/inav/wiki ; ELRS: https://www.expresslrs.org/ ; EdgeTX: https://edgetx.gitbook.io/ ; board pinout: https://www.mateksys.com/?portfolio=f405-wing-v2 ).

### Tools & consumables you will need
Soldering iron (fine tip) + 60/40 rosin solder + flux · heat-shrink assortment · **digital multimeter** (continuity + DC volts — you cannot do this build safely without one) · hex drivers / small Phillips · thread-lock (blue) · double-sided foam / vibration-damping tape · hook-and-loop battery straps · thin & medium CA glue (only if fitting slats) · zip ties + cable sleeve · USB-C cable · wire strippers · a LiPo-safe bench area.

---

## Equipment Specifications

| Component | Model / Specification | Source |
| :--- | :--- | :--- |
| **Airframe** | E-Flite Turbo Timber Evolution 1.5m STOL | — |
| **Flight Controller** | MATEKSYS F405-WING-V2 (INAV, target `MATEKF405SE`) | mateksys.com |
| **Receiver** | RadioMaster RP3 V2 ExpressLRS 2.4 GHz Nano Diversity (CRSF, ELRS v3) | RP3 manual |
| **Transmitter** | RadioMaster Boxer (EdgeTX), internal ELRS 2.4 GHz | — |
| **Motor** | E-flite BL10 800Kv, 14-pole outrunner (EFLM17552) | Airframe manual p.3 |
| **ESC** | Spektrum Avian **60A** Brushless Smart ESC, 3S–6S (SPMXAE1060); stock IC3 removed, power leads **soldered directly to the FC** | Airframe manual p.3 |
| **Aileron Servos** | 2× Miuxei MG90S metal-gear (4.8–6.0 V) on S3/S4 | MG90S datasheet |
| **Elev / Rud / Flap Servos** | Stock Spektrum SPMSA370 9 g metal-gear digital | Airframe manual p.3 |
| **Battery** | Zeee 4S 3300 mAh 100C LiPo (XT60 retrofit) | Build log §3 |
| **GPS** | HGLRC Mini M100 (M10, UBLOX 115200, **GPS-only, no compass**) | M100 manual |
| **FPV** | DJI O4 Air Unit + DJI Goggles N3 | DJI O4 manual |
| **Software** | INAV 9.1.1 (**do not use 6.x/7.0**) + EdgeTX 2.8+ | — |

> [!IMPORTANT]
> **Pin the INAV version.** The F405-WING-**V2** uses an **ICM42688-P** gyro and **DPS310** baro. Older `MATEKF405SE` builds (INAV 6.0/7.0) fail to detect these (connect, then drop). This build is pinned to **INAV 9.1.1** (target `MATEKF405SE` is unchanged for 9.x); minimum **7.1**. In CLI `status` the ICM42688-P is reported as **`ICM42605`** (shared driver). **Normal, not a fault.**

### Master Pin / Port / Channel Map (identical across every project document)

| FC Resource | Connected To | Notes |
| :--- | :--- | :--- |
| **`+` / `−` (BAT/ESC) pads** | Battery (via a male-XT60 pigtail) **and** the ESC power leads (soldered), both on the FC | Power hub; pack voltage into the FC and its internal BECs; the shunt measures the **ESC leg** (motor current) |
| **S1** | Avian ESC throttle **signal + ground only** | ESC power is on the BAT/ESC pads (above); red BEC wire **left disconnected** |
| **S2** | *Spare* | — |
| **S3** | Right Aileron (MG90S) | Vx rail (live by default) |
| **S4** | Left Aileron (MG90S) | Vx rail (live by default) |
| **S5** | Elevator (SPMSA370) | Vx rail — needs Vx2→Vx bridge |
| **S6** | Rudder (SPMSA370) | Vx rail — needs Vx2→Vx bridge |
| **S7** | Flaps Y-harness (SPMSA370 ×2) | Vx rail — needs Vx2→Vx bridge |
| **UART1** (TX1/RX1) | DJI O4 Air Unit | MSP DisplayPort |
| **UART2** (TX2/RX2) | RP3 receiver | CRSF (SoftSerial on TX2 **must be OFF**) |
| **UART3** (TX3/RX3) | HGLRC M100 GPS | UBLOX 115200 |
| **Vx BEC** | Servo rail | **Set to 6.0 V** (Phase 2) |
| **5V BEC** | RP3, GPS, FC logic | — |
| **9V/12V BEC** (dedicated video BEC) | DJI O4 power | Never raw VBAT; **9 V default — leave the `12V` pad open** |

| Radio Channel | Function | Detail |
| :--- | :--- | :--- |
| CH1 | Roll (aileron stick) | 100% linear, no mix in EdgeTX |
| CH2 | Pitch (elevator stick) | 100% linear |
| CH3 | Throttle | 100% linear |
| CH4 | Yaw (rudder stick) | 100% linear |
| **CH5 (AUX1)** | **ARM** | ELRS binary switch — **never** a servo/analog |
| CH6 (AUX2) | Flaps | 3-position switch |
| CH7 (AUX3) | Flight Mode | 3-position: Manual / Angle / Horizon |

**Sensor scales (MATEK F405-WING-V2):** current scale = **150** (MATEK-confirmed for the V2's onboard current sensor — 0.25 mR shunt, 100 A continuous / 220 A peak; *not* the original F405-WING's 317). Battery voltage divider = **1100** (the INAV `MATEKF405SE` target default — verify/trim against a known voltage with a multimeter).

---

## Channel & Mixer Architecture — read this before touching the radio

**The flight controller is the mixer. The radio is a dumb, linear stick sender.**

- EdgeTX sends **raw, unmixed, 100% linear CH1–CH4** (Roll, Pitch, Throttle, Yaw). No dual rates, expo, travel trimming, or direction reversing on the radio.
- **All** aileron behavior — endpoints, sub-trim, differential, flaperons, spoilerons — is set **in INAV**, on FC outputs **S3/S4**.
- **Never** map ailerons to CH2/CH7, never tune aileron travel in the EdgeTX **OUTPUTS** screen, and never plug a servo into the receiver. (Mapping a servo to the CH5/AUX1 arm channel is exactly what melted the stock aileron servos — see the build log.)

> [!CAUTION]
> If any instruction — including older notes on this aircraft — tells you to trim aileron travel in EdgeTX or wire a servo to the RX, **reject it.** Leave EdgeTX CH1–4 at 100% and do the work in INAV.

### Why only ONE aileron channel (CH1) for two independent aileron servos?

This trips up almost everyone converting a Y-harness plane, so read it carefully. **"Independent aileron servos" and "independent aileron channels" are different layers:**

- **Radio layer (EdgeTX → ELRS → FC):** the radio sends **one Roll command on CH1**. It does not know — and does not need to know — that there are two aileron servos. It just says "roll right, this much."
- **FC layer (INAV mixer):** INAV takes that single Roll input and drives **two independent outputs, S3 and S4, in opposite directions** (one servo rule at **+100%**, the other at **−100%**). Because each aileron is now its own FC output instead of sharing a Y-lead, INAV can *additionally* apply per-aileron **differential, flaperon droop, spoileron, sub-trim, and endpoints** — none of which is possible on a shared Y-bus.

So **bypassing the factory aileron Y-harness buys you two independently drivable FC outputs, not two radio channels.** One Roll channel in, two mixed aileron outputs out — the FC does the split. If you instead sent *two* aileron channels from the radio, you'd be moving the mixing back into EdgeTX (and re-creating the exact class of setup that melted the stock servos). **A single CH1 for roll is correct.** The dual-output split is configured in **Phase 8**; per-aileron behavior in **Phase 12**.

> The stock **flaps stay on their factory Y-harness on a single output (S7)** — both flap servos share one signal and droop together. Only the **ailerons** get independent outputs (S3/S4). This is why the channel map shows one aileron channel and one flap channel, yet the wiring uses two aileron outputs and one flap output.

---

## Order of Operations

```mermaid
graph TD
    subgraph BENCH["A · Bench & Radio Prep"]
        P1["1 · Transmitter (EdgeTX+ELRS)"] --> P2["2 · FC Prep (Vx 6.0V)"] --> P3["3 · Flash INAV"]
    end
    subgraph AIR["B · Airframe Build"]
        P4["4 · Airframe Assembly"]
    end
    subgraph WIRE["C · Power & Wiring"]
        P5["5 · XT60 Power"] --> P6["6 · Solder All Harnesses"]
    end
    subgraph CFG1["D · First Config"]
        P7["7 · Ports, RX, Bind"] --> P8["8 · Mixer & Servo Map"]
    end
    subgraph MOUNT["E · Install in Airframe"]
        P9["9 · Mount FC/RX/GPS/O4/ESC/Servos"]
    end
    subgraph CFG2["F · Full Config"]
        P10["10 · Accel, Modes, OSD"] --> P11["11 · GPS Fix"] --> P12["12 · Directions, Throws, Mixes"]
    end
    subgraph FLY["G · Safety & Flight"]
        P13["13 · ESC Cal, Disarm, Failsafe, Link"] --> P14["14 · CG Validation"] --> P15["15 · Pre-Flight & Maiden"]
    end
    P3 --> P4 --> P5
    P6 --> P7
    P8 --> P9 --> P10
    P12 --> P13
```

---

# PART A · BENCH & RADIO PREP

## Phase 1: Radio Transmitter (RadioMaster Boxer / EdgeTX) Setup

Do this **first**, before any battery touches the plane. It costs nothing and catches radio-side mistakes early.

### 1.1 Firmware & ExpressLRS Lua
1. Confirm the Boxer runs **EdgeTX 2.8 or newer** (`SYS` → *Version*).
2. Copy **`ExpressLRS.lua`** into `SCRIPTS/TOOLS` on the SD card (match the Lua to ELRS v3).
3. `SYS` → **ExpressLRS**, then set:
   - **Packet Rate:** `250Hz` (best latency/range balance for a park/STOL plane; drop to `150Hz` for more range margin).
   - **Telemetry Ratio:** `Std` (or `1:64`).
   - **Power:** start at `100mW`.

### 1.2 Model profile
1. `MDL` → create a new model **`Turbo Timber`** from a **blank/ACRO** template (no pre-built mixes).
2. Internal RF → Mode **`CRSF`**, Status **On**.

### 1.3 Channel order & mixer map
Set CH1–CH4 as **100% linear** inputs; assign switches to CH5–CH7. **No dual rates, expo, or travel limits on the radio.**

| Channel | Input / Switch | Function | Endpoints |
| :--- | :--- | :--- | :--- |
| CH1 | Aileron stick `Ail` | Roll | −100% / +100% |
| CH2 | Elevator stick `Ele` | Pitch | −100% / +100% |
| CH3 | Throttle stick `Thr` | Throttle | −100% / +100% |
| CH4 | Rudder stick `Rud` | Yaw | −100% / +100% |
| **CH5 (AUX1)** | 2-pos switch `SF` | **ARM** | 1000 µs = Disarmed, 2000 µs = Armed |
| CH6 (AUX2) | 3-pos switch `SE` | Flaps | Up=1000 / Half=1500 / Full=2000 µs |
| CH7 (AUX3) | 3-pos switch `SA` | Flight Mode | Manual / Angle / Horizon |

> [!IMPORTANT]
> **ELRS CH5 rule:** ExpressLRS hard-reserves CH5 (AUX1) as a 1-bit binary Arm switch. It **cannot** pass smooth analog. Never assign a servo or proportional control to CH5.

**✅ How to verify:** Open the model's **Channel Monitor**. CH1–4 sweep smoothly −100↔+100 and return to 0 at center; CH5 snaps between two positions with `SF`; CH6/CH7 show three discrete steps. <!-- PHOTO: EdgeTX channel monitor showing CH1-4 sweep and CH5 snap -->

**Checkpoint 1:** Boxer on EdgeTX 2.8+, ELRS internal RF on CRSF at your chosen packet rate, channel map verified in the monitor.

---

## Phase 2: Flight Controller Bench Preparation (Servo Power Rail)

Board **unpowered**, off USB and battery, on an anti-static surface.

### 2.1 Why the Vx rail needs bridging
The F405-WING-V2 isolates clean 5 V logic from "dirty" servo power. The servo rail is fed by a dedicated **5 A adjustable BEC called `Vx`**:
- **S3/S4 (ailerons) are already on the Vx rail** — no bridge needed.
- **S5–S9 have dead `+` pins until you bridge `Vx2` → `Vx`.** The `Vx2` pads are non-functional as shipped; bridging them ties S5–S9 to the same 5 A Vx pool. *(Source: MATEK F405-WING-V2 page; corroborated by the F405-WMN/WSE family manuals showing S3–S6 on the Vx rail.)*

### 2.2 Bridge Vx2 → Vx
1. Flip the board to the **bottom**. Under the S1–S9 header row, find the adjacent **`Vx`** and **`Vx2`** pads.
2. Flux both, then melt one clean solder bridge across them. <!-- PHOTO: bottom of F405-WING-V2 with Vx-to-Vx2 solder bridge -->

**✅ How to verify:** With a multimeter in continuity mode, the two pads now beep as connected; no bridge to any neighboring pad.

### 2.3 Set the Vx voltage to 6.0 V
**This build commits to Vx = 6.0 V everywhere.** The MG90S is rated **4.8–6.0 V** (2.2 kgf·cm / 0.08 s·60° at 6 V vs 1.8 kgf·cm / 0.1 s·60° at 4.8 V — *MG90S datasheet*); 6.0 V gives the torque/speed the big STOL ailerons and flaps need to fight wind without stalling. The stock SPMSA370 digital servos are likewise rated to 6.0 V.

> [!WARNING]
> **Never bridge the `7.2` pad** — 7.2 V cooks the MG90S instantly.

**How Vx voltage is set on this board** *(MATEK F405-WING-V2, [official spec](https://www.mateksys.com/?portfolio=f405-wing-v2))*: the Vx BEC is **5 V by default**, raised by bridging **one** of two solder-jumper pads labeled **`6V`** and **`7.2`** (`7V2`). Key points that differ from many other FCs:
- There is **no `5V` pad and no factory bridge to remove.** 5 V is simply what you get when *neither* pad is bridged — nothing to "wipe away."
- These two voltage pads are a **separate feature from the `Vx2`→`Vx` servo-rail bridge in 2.2.** They are **not next to the servo rails** — they sit on a different part of the board. **Identify them by their `6V` / `7.2` silkscreen label, not by location.**

1. Confirm **both** the `6V` and `7.2` pads are **open/unbridged** — this is the factory 5 V default.
2. Bridge **only the `6V` pad** with a small drop of solder. **Leave the `7.2` pad open.**
3. Never bridge both pads, and never bridge `7.2`.

*(For a stable 6 V output, MATEK notes the input must be > Vx + 1 V, i.e. > 7 V — 4S easily satisfies this.)*

**Checkpoint 2:** One clean `Vx2`→`Vx` servo-rail bridge (continuity-confirmed); the `6V` voltage pad bridged and the `7.2` pad open; no stray solder. Actual rail voltage is metered under power in Phase 9.

---

## Phase 3: Flash INAV (bare board)

Flash before wiring, while the **BOOT** button and USB-C port are easy to reach. **USB only — no battery.**

### 3.1 Configurator & (macOS) permissions
1. Install **INAV Configurator** matching the firmware line (use the **9.x** Configurator for INAV 9.1.1 — the Configurator major version should match the firmware).
2. macOS only: clear quarantine — `sudo xattr -rd com.apple.quarantine /Applications/iNav\ Configurator.app` — then *System Settings → Privacy & Security → "Allow accessories to connect" → Always*. Confirm a serial path with `ls /dev/cu.usb*`.

### 3.2 DFU & flash
1. Hold the board's **BOOT** button, insert USB-C, release. The Configurator's top-right shows **DFU**.
2. **Firmware Flasher** (bottom-left of the welcome screen, *before* Connect).
3. Target **`MATEKF405SE`**, firmware **INAV 9.1.1**, **Full Chip Erase = ON**. Load Firmware (Online) → Flash.

**✅ How to verify:** Reconnect in normal serial mode. On the **Setup** tab the 3D aircraft model tracks board motion (gyro/accel alive) and a **baro** is listed. In the **CLI**, type `status` — the gyro may read **`ICM42605`** (that is the ICM42688-P; normal). If sensors are missing you are on too-old firmware — reflash INAV 9.1.1 (do **not** drop to 6.x/7.0).

> [!NOTE]
> **What's different on INAV 9.1.1 (handled in the phases below):**
> - **Flexible motor/servo output allocation** (9.0) — the preset may put functions on different physical outputs than older INAV, so you **verify/assign function→output** in the Outputs tab (Phase 8.2), prop-off, before first power-up.
> - **DJI OSD via a `VTX (MSP + DisplayPort)` peripheral** (not the plain MSP toggle) + a DJI **HD** video system (Phase 10.3).
> - **GPS preset system with M8/M9/M10 auto-detection** — use the **M10** preset for the M100 (Phase 11); the default `gps_ublox_nav_hz` is now 8 Hz.
> - Configurator major version should match firmware — use the **9.x Configurator** with INAV 9.1.1.

**Checkpoint 3:** INAV 9.1.1 on `MATEKF405SE`; Setup responds to motion; baro present.

---

# PART B · AIRFRAME BUILD

## Phase 4: Airframe Mechanical Assembly

Build (or, if converting an already-assembled BNF/PNP, strip the stock electronics and re-verify) the airframe to a "rolling glider": gear on, tail on, wings joined, control surfaces hinged and moving freely — **electronics not yet installed.** Fastener callouts are from the airframe manual.

> [!WARNING]
> Do not install the propeller or spinner at any point in this guide until Phase 15. Keep the motor unable to spin a prop while you work.

### 4.1 Landing gear
1. Insert the **left** main-gear leg into the fuselage-side pocket over the aluminum pivot block; thread the **M2.5 × 10 mm** machine screws into the block. Repeat for the **right**.
2. Mount the two spring assemblies to the pre-installed plastic bracket between the legs with **3 × 10 mm** self-tapping screws; clamp them at the joiner with the **2 × 6 mm** self-tapping screws. <!-- PHOTO: landing gear + spring assemblies installed -->

**✅ How to verify:** Gear is firm, legs symmetric, plane rolls straight.

### 4.2 Horizontal & vertical stabilizer / tail surfaces
1. Slide the horizontal-stabilizer joiner (**A**) into the hole at the rear of the fuselage.
2. Flex each elevator up/down several times to free the hinge.
3. Fit the two-piece (L/R) horizontal stabilizer, **control horns facing down**; secure with two **3 × 12 mm** self-tapping screws (**B**).
4. **Pushrod keepers:** insert each pushrod's 90° bend into the **outer** hole of the control horn, then into the keeper; rotate the keeper and press it onto the pushrod until it clicks. <!-- PHOTO: horizontal stab installed, control horn down, pushrod keeper engaged -->

**✅ How to verify:** Elevator and rudder swing full travel with no binding; pushrod keepers hold; horns point the correct way (elevator horn down).

### 4.3 Wings — slats decision, then join
**Choose slats on or off first — it changes the CG datum edge and flight feel:**
- **Slats OFF** (recommended default here): better high-speed behavior. This is the configuration the **60 mm CG** in this guide assumes. Apply the rectangular decals over the slat locations.
- **Slats ON:** maximum slow-speed/STOL. Remove the foam slat-pocket covers, apply medium CA to each pocket, and mount each slat **rounded edge forward**, matching the **L/R** labels.

Then join the wing:
1. Insert the **wing joiner tube (B)** and slide the left and right halves together.
2. Secure the halves with the **wing bracket (C)**.
3. Set the wing aside for now; final installation onto the fuselage happens in Phase 9 after servos and wiring are routed. <!-- PHOTO: wing joiner tube and bracket -->

**✅ How to verify:** Halves seat flush with no gap at the root; ailerons and flaps move freely by hand; slats (if fitted) are firmly bonded and symmetric.

**Checkpoint 4:** Airframe is a complete rolling glider — gear, tail, and wing assembled, all control surfaces hinged and free — with **no electronics installed yet** and **no prop.**

---

# PART C · POWER & WIRING

## Phase 5: Power System — Power Path & XT60

### 5.1 How power flows (read first — the FC is the power hub)
The MATEK `+`/`−` pads are labeled **BAT/ESC** because **both the battery and the ESC's thick power leads land on them.** The board joins them internally through its 0.25 mR current-sense shunt:

```
Battery ─(one XT60)─►  FC  +/−  (BAT/ESC pads)  ─[0.25 mR shunt]─►  ESC power leads ─► motor
                            └─ pack voltage also powers the FC and its 5V / Vx / 9V BECs (tapped at BAT+)
```

- There is exactly **one high-current plug in this build — the battery's XT60 — and it connects to the FC**, not to the ESC.
- The **ESC's thick power leads solder directly to the FC's BAT/ESC pads** (done in Phase 6.1). No connector on the ESC power leads — hard-wiring them keeps high-current resistance to a minimum (the point of the retrofit).
- Routing all motor current *through the FC* is what lets its onboard current sensor read motor draw (scale 150) — the reason this guide reads current / RPM / voltage from the **FC's own sensors**, not the ESC.

> [!WARNING]
> Do **not** plug the battery straight into the ESC. If motor current bypasses the FC, the FC's current sensor reads ~0 and the OSD current/mAh is useless — and you lose the single-point power hub.

> [!NOTE]
> **ESC identity (RESOLVED — was VERIFY #2).** The airframe manual (p.3) confirms the stock ESC is a **Spektrum Avian 60A Brushless Smart ESC, 3S–6S, IC3 connector (SPMXAE1060)**; on this build its stock IC3 is removed and its **power leads solder directly to the FC's BAT/ESC pads** (Phase 6.1) — so ESC current runs through the FC's current shunt. The build's only XT60 is the battery ↔ FC pigtail. (An earlier build note said "80A" — that was wrong; go by the manual and the `SPMXAE1060` case label.) 4S is within the 60A's 3–6S range; the build log measured ~50–55 A at full throttle, near the 60A's continuous rating — keep current headroom in mind, but no wiring/config change is needed (the ESC BEC is left disconnected regardless).

### 5.2 Connectors (battery female XT60 · one male-XT60 FC power pigtail)
- The **battery carries a female XT60** (recessed sockets — the safe convention for an always-live pack).
- Build **one power pigtail** (short 12–14 AWG `+`/`−` leads) and **solder its tails to the FC's BAT/ESC pads.** On its input end fit a **male XT60** — the pack's female plug mates here. This is the one connector you plug and unplug.
- **Solder the ESC's thick power leads directly to the same FC BAT/ESC pads** (remove any connector on the ESC power leads first). Hard-wiring keeps high-current resistance to a minimum, and the ESC's current lands on the FC pads.
- Net — **the build has exactly one XT60** (battery ↔ FC pigtail); the ESC is hard-wired to the board. The single power hub: **battery → pigtail (male XT60) → FC BAT/ESC pads → ESC**, with the ESC leg through the FC current shunt.

### 5.3 Soldering protocol for heavy leads (mandatory)
- Iron **380–400 °C (715–750 °F)**; 60/40 rosin-core; ~3–4 s per joint on 12–14 AWG.
- **One wire at a time on anything already attached to a battery:** never have `+` and `−` bare at once — a bridged red+black is a dead short.
  1. Cut/strip **only the RED (+)** first; slide heat-shrink on; flux; pre-tin.
  2. Pre-tin the XT60 cup; fuse; cool to a shiny joint; shrink **fully over the red joint before touching BLACK (−)**.
  3. Repeat for **BLACK (−)**.
- **Match polarity end-to-end:** on every XT60, `+` meets `+`. Meter each mated pair before the first plug-in — a reversed high-current joint is instant destruction.

**✅ How to verify:** Every heavy joint shiny and fully insulated; no exposed copper; across each mated XT60 the meter reads `+`↔`+` / `−`↔`−` and **no** `+`-to-`−` continuity.

**Checkpoint 5:** Battery on a female XT60; FC power pigtail built with a **male XT60** input for the battery, ready to solder to the FC BAT/ESC pads in 6.1; ESC power leads stripped and ready to solder to those same pads (stock connector removed); polarity matched everywhere; ESC = Avian 60A (SPMXAE1060).

---

## Phase 6: Solder All Harnesses (bench)

**Wiring is a first-class deliverable.** Solder every data/power harness to the FC on the bench, **board unpowered** (USB out, battery out), before anything is mounted. Serial data lines **always cross** (TX↔RX). Leave a **1–2 inch service loop** on each harness so you can route and mount without strain.

> [!NOTE]
> **Wire colors:** the DJI O4 and MG90S are color-standardized (used below). The **RP3 CRSF pigtail and the M100 GPS pigtail colors are NOT standardized** across batches — **match those by pad silkscreen, not color.**

### 6.1 Solder the power pigtail + ESC power leads → FC `+` / `−` (BAT/ESC) pads
Solder the Phase-5 **power pigtail's** two heavy `+`/`−` tails **and the ESC's two thick power leads** to the FC's **BAT/ESC pads.** This makes the FC the power hub: the **battery** (via the pigtail's male XT60) and the **ESC** (its power leads soldered directly to these pads) both feed these pads. **The ESC's thick power leads go here — NOT to S1** (S1 gets only the thin signal lead, 6.2).

| From | Wire | To (FC pad) | Reason |
| :--- | :--- | :--- | :--- |
| Pigtail `+` tail (battery input) | Red (12–14 AWG) | the **`+` (BAT/ESC) pad** | Pack voltage in (feeds the FC + its BECs) |
| Pigtail `−` tail | Black (12–14 AWG) | the **`−` (BAT/ESC) pad** | Common ground / current return |
| ESC power `+` | Red (thick) | the **`+` (BAT/ESC) pad** | Battery voltage to the ESC — the ESC leg passes through the shunt (the measured current) |
| ESC power `−` | Black (thick) | the **`−` (BAT/ESC) pad** | ESC ground / current return |

The `+`/`−` pads are the board's **Battery & ESC power pads**, rated **9–30 V DC (3–6S LiPo)**; the in-line **current sensor** is a 0.25 mR shunt rated **100 A continuous / 220 A peak** (this build draws ~50–55 A, well inside it). Because the ESC feeds from these pads through the shunt, the shunt measures the **ESC leg** (motor current) — the source of the OSD/telemetry current and mAh readings. (The FC's own electronics/BEC draw taps at BAT+ and is not included in that figure.)

> [!TIP]
> Tin the FC pads first, then reflow each tinned tail onto them; keep the `+`/`−` tails short and equal. The board provides BAT/ESC pad positions for both a battery and an ESC lead — use them, or double the pigtail tail onto one pair.

**✅ How to verify:** Nothing plugged in, ohm-check the FC `+`↔`−` pads — open/high, **not** 0 Ω (0 Ω = solder-bridge short; fix before any pack goes in). Later, with a charged pack (Phase 7+), the OSD shows sane pack voltage and a **non-zero current at part-throttle (prop off)** — proof the shunt sees ESC current.

### 6.2 Avian ESC → S1 (signal + ground only) · Motor → ESC
The ESC's **thick power leads already went to the FC BAT/ESC pads (6.1).** Here you wire only its **thin throttle signal lead** to S1, and the motor.

The Avian throttle lead is a standard 3-wire servo connector: **Signal**, **BEC + (center pin)**, **BEC −**. Typical colors are signal white/orange, BEC + red, BEC − brown/black, but **identify by connector position, not color** (colors vary by batch). The **center pin is the BEC + — that is the wire to leave disconnected.**

| From (ESC throttle lead) | Wire | To (FC) | Reason |
| :--- | :--- | :--- | :--- |
| Signal | White/Orange | **S1 signal** | INAV throttle PWM (1000–2000 µs) to the ESC |
| BEC − (ground) | Brown/Black | **S1 ground (−)** | Shared signal ground — the ESC needs it to read the pulse |
| **BEC + (red)** | Red | **LEAVE DISCONNECTED — insulate** | See warning |

> [!WARNING]
> **Leave the ESC red BEC wire disconnected and insulated.** The Avian 60A BEC outputs **6 V or 7.2 V** (*Avian manual p.4*) — at or above the MG90S's 6 V ceiling. If it reaches the Vx rail it back-feeds the 6 V-max MG90S and fights the Vx BEC — the same class of power-rail conflict that melted the stock servos. The Avian manual independently warns **not to power the RC rail from a second source** while the throttle lead is live. Run **signal + ground only** to S1; INAV supplies its own current/voltage sensing, so you lose nothing.

**Motor → ESC:** connect the three motor wires to the three ESC leads **in any order**. Spin direction is set (prop off) in Phase 9 — if wrong, **swap any two** wires (*Avian manual*).

**✅ How to verify:** ESC red wire is capped/heat-shrunk and cannot touch any pad; motor bullets fully seated.

### 6.3 RP3 Receiver → UART2 (CRSF)
Match by pad (RP3 pads: `R T 5V gnd` — *RP3 manual*).

| From (RP3 pad) | To (FC pad) | Reason |
| :--- | :--- | :--- |
| **T** (TX) | **RX2** | RX transmits stick/CRSF data to the FC (cross) |
| **R** (RX) | **TX2** | FC sends telemetry back to the RX (cross) |
| **5V** | **5V** | RP3 runs on 5 V; this pad is live on USB, so you can bind without a LiPo |
| **GND** | **G** | Common ground |

> [!IMPORTANT]
> **SoftSerial on TX2 must be OFF** in INAV (you'll disable it in Phase 7). The board enables `SoftSerial_Tx1` on the TX2 pad by default (for SmartPort); with CRSF on UART2 it corrupts the link.

**✅ How to verify:** Continuity RP3 `T`→FC `RX2` and RP3 `R`→FC `TX2` — confirm the **cross** (TX→TX is the #1 CRSF mistake). Functional stick test is Phase 7.

### 6.4 HGLRC M100 GPS → UART3 (UBLOX 115200)
GPS-only module — **no magnetometer, so there is NO compass/I²C wiring.** Match by pad (M100 pads: `RX TX 5V GND` — *M100 manual*).

| From (GPS pad) | To (FC pad) | Reason |
| :--- | :--- | :--- |
| **TX** | **RX3** | GPS sends UBLOX position data to the FC (cross) |
| **RX** | **TX3** | FC sends config to the GPS (cross) |
| **5V** | **5V** | Module runs 3.3–5 V; use the FC 5 V BEC |
| **GND** | **G** | Common ground |

**✅ How to verify:** Continuity on the two crosses; identify the antenna's ceramic patch (goes up in Phase 9).

### 6.5 DJI O4 Air Unit → UART1 (MSP DisplayPort)
The 3-in-1 cable is 6 wires. **Colors are DJI-standard (confirmed, *DJI O4 manual p.10*):**

| From (O4 wire) | Color | To (FC) | Reason |
| :--- | :--- | :--- | :--- |
| **VCC** | Red | **video BEC output pad** (9 V) | O4 power. Non-Pro O4 input range **3.7–13.2 V**, so 9 V is correct |
| **GND (power)** | Black | **G** | Power ground |
| **TX** (air-unit transmit) | **Grey** | **RX1** | O4 → FC OSD data (cross) |
| **RX** (air-unit receive) | **White** | **TX1** | FC → O4 OSD data (cross) |
| **GND (signal)** | Brown | **G** | Signal ground |
| **S.Bus** | Yellow | **UNUSED — insulate** | RC comes from ELRS, not the O4 |

> [!CAUTION]
> **White and Grey are easy to reverse.** Per DJI's own table, **Grey is the air-unit TX (→ FC RX1)** and **White is the air-unit RX (→ FC TX1)**. Backwards = black OSD.

> [!WARNING]
> **DJI power comes only from the dedicated video BEC — never raw VBAT.** Motor spikes on 4S can kill the video board. This BEC **outputs 9 V by default; bridging the pad labeled `12V` selects 12 V.** For the O4, **leave the `12V` pad open (9 V)** — 9 V is within the O4's 3.7–13.2 V range and is what this build uses. The O4 needs **≥10 W**; the Matek **9 V / 2 A = 18 W** satisfies it (*DJI O4 manual p.11*). Tape off the **Yellow SBUS** so it can't short.

**✅ How to verify:** Continuity Grey→RX1 and White→TX1; Yellow insulated. Live 9 V check and OSD come in Phase 10.

### 6.6 Servo leads → S3 / S4 / S5 / S6 / S7
MG90S leads are **signal (orange), + (red), − (brown)** (*MG90S datasheet*); the stock Spektrum SPMSA370 leads use the same 3-pin order — **match by position (signal / + / −), not color.** If the servos won't reach the FC once mounted, add matched servo extensions now (solder + heat-shrink, or use locking connectors). Do **not** mount servos yet.

| Surface | FC Output | Servo | Rail |
| :--- | :--- | :--- | :--- |
| Right Aileron | **S3** | MG90S | Vx (live) |
| Left Aileron | **S4** | MG90S | Vx (live) |
| Elevator | **S5** | SPMSA370 | Vx (via Phase 2 bridge) |
| Rudder | **S6** | SPMSA370 | Vx (via Phase 2 bridge) |
| Flaps (Y-harness) | **S7** | SPMSA370 ×2 | Vx (via Phase 2 bridge) |

Ailerons run **independent lines** — the factory shared wing Y-bus for ailerons is bypassed (that shared rail is what thermally overloaded and destroyed the stock servos). Only the two flaps share their factory Y-harness on S7.

**✅ How to verify:** Each 3-pin lead oriented so signal/+/− match the board rail; nothing plugged into the receiver; aileron lines independent of the flap bus.

**Checkpoint 6:** XT60 power pigtail soldered to the FC BAT/ESC pads with the ESC on the same node; every data harness soldered with a service loop; ESC red BEC wire insulated; O4 Grey→RX1/White→TX1 with Yellow taped; both GPS/RX crosses continuity-checked; FC `+`↔`−` not shorted. Nothing powered yet.

---

# PART D · FIRST CONFIG (before mounting)

Do these two config phases now, while the FC is still loose and easy to reach over USB. You need the receiver working and the mixer set **before** you power servos to center them in Phase 9.

## Phase 7: INAV Ports, CRSF Receiver & Bind

### 7.1 Ports
**Ports** tab:
- **UART2** → **Serial RX = ON** (this is the CRSF receiver).
- **UART1** → leave for now; in Phase 10 you'll set its **Peripheral** to the DJI OSD option (do **not** enable the plain MSP toggle here).
- **UART3** → leave for now; set to **GPS** in Phase 11.
- **Disable all SoftSerial / CPU-serial** options (kills the TX2-pad SoftSerial that fights CRSF). Save & Reboot.

> [!NOTE]
> **INAV 9 tip:** each function has one column — *Serial RX*, the *Configuration/MSP* toggle, and the *Peripheral* drop-down are independent. The receiver uses **Serial RX**; the DJI unit uses a **Peripheral** (Phase 10); the GPS uses a **Peripheral = GPS** (Phase 11). Don't set MSP on the receiver or DJI UARTs.

### 7.2 Receiver
**Receiver** tab → Receiver Type **Serial (via UART)**, Provider **CRSF** → Save & Reboot.

### 7.3 Bind the RP3
Bind by **binding phrase** (same phrase in the ELRS Lua and RX firmware), or traditionally: power the TX **off**, **power-cycle the RX 3×** rapidly → LED **quick double-blink** = bind mode → power TX on → **`ExpressLRS.lua`** → **Bind** → solid RX LED = bound (*RP3 manual*).

**✅ How to verify:** In the **Receiver** tab, sticks move CH1–4 **1000↔2000 µs** (center ~1500); `SF` toggles CH5 1000↔2000; `SE`/`SA` give three steps on CH6/CH7. No jitter. If sticks don't move, re-check the TX2↔RX2 cross (6.3).

**Checkpoint 7:** Bound (solid LED); all channels correct; SoftSerial disabled.

## Phase 8: Mixer & Servo Mapping — Dual Ailerons + Flaps

This is where the single CH1 Roll input becomes two independent aileron outputs, and where the flap output is prepared. (Fine-tuning — directions, throws, differential, flaperons — happens in Phase 12 once linkages exist.)

### 8.1 Apply the platform preset
1. **Mixer** tab → Platform Type **Airplane** → preset **`Airplane with Dual Ailerons and Flaps`**. Save & Reboot.
2. This auto-generates the **servo mixer rules** (the "smix"). For this build they should read like the table below. (INAV uses British spelling — **`Stabilised`** — and the exact input labels can vary slightly by version; confirm against your Configurator.)

| Servo (surface) | Input source | Weight | Meaning |
| :--- | :--- | :--- | :--- |
| Right Aileron | **Stabilised Roll** | **+100** | Rolls one way |
| Left Aileron | **Stabilised Roll** | **−100** | Rolls the opposite way (mirror) — this is the dual-aileron split |
| Elevator | **Stabilised Pitch** | +100 | Pitch |
| Rudder | **Stabilised Yaw** | +100 | Yaw |
| Flaps | **RC Channel 6** | +100 | Driven by the CH6 flap switch (set in 8.3 / Phase 12.4) |

> The two aileron rows are **the same input (Stabilised Roll) at opposite weights (+100 / −100)** — that is exactly how one Roll channel produces opposite deflection on two independent outputs. Do **not** add a second aileron *radio* channel.

### 8.2 Map the rules to the correct physical pins (S3/S4/S5/S6/S7)
Each function must land on the pin you actually wired. Our map: **S1 Motor · S3 Right Aileron · S4 Left Aileron · S5 Elevator · S6 Rudder · S7 Flaps.**

> [!IMPORTANT]
> **INAV 9 changed output allocation.** INAV 9.0 introduced **flexible motor/servo allocation**, and INAV 9.1's Configurator **corrected servo numbering** and expanded the **Outputs** tab. This means the default preset may assign functions to *different physical outputs than earlier INAV* — so you **must** verify (and, if needed, reassign) each function-to-output mapping in the **Outputs / Mixer** tab rather than assuming. Do this **prop-off, before first battery power-up.**

1. In the **Outputs** tab, set/confirm each servo function targets its wired pin (Right Ail→S3, Left Ail→S4, Elevator→S5, Rudder→S6, Flaps→S7, Motor→S1). In INAV 9 you can assign the function to the output directly here.
2. If a function comes out on the wrong pin, **reassign it in INAV** — do not re-solder unless a given output genuinely can't be remapped.
3. **Physical proof** (done in Phase 9/12 once linkages exist): move each surface and confirm the *correct physical servo* responds. INAV's numbering being "right" on screen still has to match reality.

### 8.3 Prepare the flap output
The two stock flap servos share the factory **Y-harness on the single output S7**, so use **one** flap servo rule (not INAV's two mirrored flap outputs — if the preset added a second flap row, keep only the S7 one). Its input is **RC Channel 6**; throws and down-elevator compensation are set in Phase 12.4.

**✅ How to verify:** In the **Outputs** tab all servo outputs sit at **~1500 µs** neutral and the motor output sits at its disarmed **minimum** (this neutral is what you center horns against in Phase 9). In the servo-mixer list you can see two aileron rows on Stabilised Roll at +100/−100, and one flap row on RC Channel 6.

**Checkpoint 8:** Preset applied; two aileron outputs split from one Roll input (+100/−100); elevator/rudder/flap rules present; every function mapped to its correct physical pin (S3/S4/S5/S6/S7); neutral at 1500 µs.

---

# PART E · INSTALL IN THE AIRFRAME

## Phase 9: Mount Every Component

Now bring the electronics into the airframe. Work with the **prop off** throughout. Where a step powers the servo rail, you'll use the LiPo (prop off) — the ESC will beep; keep hands clear of the (prop-less) motor.

### 9.1 Flight controller — orientation is critical
1. Mount the FC on the fuselage **centerline**, as close to the CG as practical, on **vibration-damping tape** (or gel pads). Keep it flat/level with the airframe's normal flight attitude.
2. **Orientation:** mount the board **component-side up** with its **defined forward reference toward the nose** (confirm your board's front marking against the MATEK pinout — do not assume an arrow). If you must mount it rotated (e.g., USB to the side for cable clearance), you **must** set the matching **Board Alignment** (yaw 90/180/270°) in INAV **Configuration** and re-verify the artificial horizon. The artificial-horizon check below is what actually proves orientation — trust it over any silkscreen assumption.
3. Route the USB port so you can reach it with the canopy off. <!-- PHOTO: FC mounted on centerline, forward reference toward nose, on damping tape -->

**✅ How to verify:** In the **Setup** tab, pitching the *nose down* pitches the on-screen model nose-down, and *right-roll* rolls it right. If any axis is mirrored/swapped, fix Board Alignment now — **an inverted axis here flips the plane on takeoff.**

### 9.2 Receiver (RP3) + diversity antennas
1. Mount the RP3 body away from the ESC, motor, and power leads (foam tape or a small tray).
2. Route the **two U.FL antennas apart** — roughly **perpendicular to each other**, their active tips clear of carbon, metal, battery, and the ESC. Separation is what makes diversity work.

**✅ How to verify (Phase 13 link check confirms it fully):** Antennas are strain-relieved (U.FL connectors don't tug), tips exposed, not coiled against metal.

### 9.3 GPS (M100)
1. Mount **antenna (ceramic patch) facing up**, with a clear view of the sky, **away from the motor, ESC, and power leads** (*M100 manual*). A common spot is on the upper fuselage/turtledeck or a small mast.
2. Secure flat so the patch stays level in cruise.

**✅ How to verify:** Patch points at the sky; no power lead runs directly beneath it. First-fix test is Phase 11.

### 9.4 DJI O4 Air Unit, camera & antennas
1. Mount the **air-unit module in a ventilated spot** — it gets hot and enters low-power mode if it can't shed heat; **do not** bury it in a sealed bay (*DJI O4 manual §2*). Optional M2 damping balls reduce jello.
2. Install the **camera the correct way up** (there is an up direction — follow the module's "this way up" marking); route the coax gently, no tight bends at its base.
3. Mount the **two O4 antennas ≥5 cm** from the video/camera modules and from metal/carbon, tips extending **out of the airframe** and visible front and rear (*DJI O4 manual §2.2*).

**✅ How to verify:** Air unit has airflow; camera is upright and level; antennas protrude clear of the foam. Live OSD verification is Phase 10.

### 9.5 ESC & motor
1. Mount the **ESC where it gets airflow** (near an intake/exhaust vent), on double-sided tape or hook-and-loop (*Avian manual, Installation & Wiring*). Keep it clear of the RX antennas.
2. Confirm the **motor** is bolted to the X-mount (four **M3 × 6 mm** screws) and the cowl is secure. Motor leads reach the ESC with slack.

**✅ How to verify — motor spin direction:** Spin direction is only meaningful **with the correct prop installed**, so the definitive check happens at the field (Phase 15): a brief low-throttle blip must **blow air backward** (thrust pulls the plane forward). If it blows forward, disconnect power and **swap any two** of the three motor-to-ESC wires (*Avian manual*), then re-check. You may note the bare-bell direction now (prop off, disarmed motor-test, extreme care), but do not rely on a specific CW/CCW rule — confirm against airflow with the prop on before flight.

### 9.6 Servos into wings/fuselage + linkage centering
This is where servo horns get their neutral. Order matters:
1. **Power the servos to neutral:** with servos plugged into S3–S7 (arms off), connect the LiPo (prop off) — INAV holds every output at **1500 µs**.
2. **Meter the rail (⚠️ VERIFY #1):** with the Vx BEC live, measure the **S3 and S4 `+` pads → expect 6.0 V**, and confirm S5–S7 `+` pads also read 6.0 V (proves the Phase 2 bridge). See the summary flag at the end.
3. **Set horns at 90°:** press each plastic horn onto its spline so the horn sits **90° to the pushrod / at the surface's neutral**, then tighten the center screw. <!-- PHOTO: aileron servo arm at 90° while powered -->
4. **Mount servo bodies** into the foam wing pockets (ailerons on S3/S4, flaps on S7) and fuselage (elevator S5, rudder S6) with the factory screws / servo tape; confirm horns clear the foam through full travel.
5. **Set linkage neutral:** with trims/sub-trims at zero and the surface's control horn set, adjust each pushrod (loosen the quick-connector/clevis, slide, re-tighten) so the **control surface sits exactly neutral** when the output is 1500 µs. Apply **blue thread-lock** to quick-connector screws.
6. **Install the wing** onto the fuselage: insert the **wing joiner tube**, seat the wing connectors into the fuselage sockets, slide the leading edge into the saddle, and tighten the **M6 × 30 mm nylon wing screws.** **Do not crush the servo/LED wiring** as the wing seats (*airframe manual*).
7. **Battery tray:** confirm the LiPo sits on hook-and-loop with straps, positioned near where CG (Phase 14) will want it; the hatch closes without pinching wires.

**✅ How to verify:** At 1500 µs every surface is mechanically centered; full stick travel gives smooth, buzz-free deflection with no linkage flex or foam rub; wing screws tight; no pinched wires; hatch closes.

**Checkpoint 9:** All components mounted and strain-relieved; FC orientation verified in the artificial horizon; **S3/S4 (and S5–S7) `+` pads read 6.0 V (⚠️ VERIFY #1)**; motor direction correct (prop off); surfaces centered at neutral; wing on; battery tray/hatch fit confirmed. **Disconnect the battery** before continuing.

---

# PART F · FULL CONFIGURATION

## Phase 10: Accelerometer Calibration, Flight Modes & OSD

### 10.1 Accelerometer 6-axis calibration
Do this **with the FC in its final mounted orientation** (in the airframe).
1. **Setup** tab → **Calibrate Accelerometer**.
2. Follow the six positions — level, on back, left side, right side, nose up, nose down — holding each dead still on a flat surface.

**✅ How to verify:** Set the plane level → the OSD/artificial horizon reads level. Lift one wing → horizon tilts the correct way.

### 10.2 Flight modes
**Modes** tab:
- **ARM** on **AUX1 (CH5)** high (2000 µs) — the *only* arm control.
- **CH7 (AUX3)** three ranges: **Manual** (no stabilization) / **Angle** (self-leveling) / **Horizon**. Place each switch position cleanly in one range.
- Leave GPS/RTH modes unassigned until Phase 11 confirms a solid fix.

**✅ How to verify:** In **Modes**, the mode boxes light as you flip `SF`/`SA`; INAV shows **ARMED** only with `SF` high and throttle low.

### 10.3 DJI O4 OSD — MSP DisplayPort (INAV 9 method)
INAV's DJI setup is simpler than Betaflight — you do **not** flip the plain **MSP** toggle on the UART. Instead use the DisplayPort **peripheral** *(ref: INAV [DJI compatible OSD](https://github.com/iNavFlight/inav/blob/master/docs/DJI%20compatible%20OSD.md))*:
1. **Ports** tab → on **UART1** (the O4's serial), set **Peripheral = `VTX (MSP + DisplayPort)`** (labeled "MSP DisplayPort" in some builds). Leave the *Configuration/MSP* column **off** for this UART. Save & Reboot. *(This one peripheral carries both MSP telemetry and the DisplayPort canvas.)*
2. **OSD** tab → set the **Video System / Format** to the DJI **HD** canvas option — in INAV 9 this is **`DJIHDCOMPAT`** (use `DJI43COMPAT` if you prefer the 4:3 layout). If the goggles show a blank or mismatched layout, try the other DJI options — the correct one depends on your O4/N3 firmware. *(CLI equivalent: `set osd_video_system = DJIHDCOMPAT`.)*
3. Place elements: Battery Voltage, Current, Capacity (mAh), Home Direction & Distance, Altitude, Ground Speed, **Link Quality / RSSI dBm**, Flight Mode, Timer, and Arming/Failsafe warnings. Save.
4. **DJI Goggles N3** → enable **Canvas Mode**.

**✅ How to verify (prop off):** Battery in → meter the **9 V pad ≈ 9 V**; the O4 boots; the goggles show the INAV OSD with **live pack voltage** that tracks reality and elements that aren't clipped off-screen (adjust video system if they are). Then disconnect the battery.

**Checkpoint 10:** Accel calibrated (level = level); ARM on CH5, three modes on CH7; OSD live in the N3.

## Phase 11: GPS Configuration & First Fix

The HGLRC M100 uses an **M10** chip. INAV **9.1** added a **GPS preset system that auto-detects the module type (M8 / M9 / M10)** and applies an optimized config — use it.

1. **Ports** → **UART3** → set **Peripheral/Function = GPS**, baud **115200**. Save & Reboot.
2. **Configuration** (GPS section) → enable GPS, protocol **UBLOX**. In INAV 9.1, let the **GPS preset auto-detect** the module and select the **M10** preset (or accept auto-detection). **No compass** — this module has none; leave magnetometer disabled (INAV flies fixed-wing fine without a compass; add an external mag only if one is installed later). Save & Reboot.
   - *Note:* INAV 9.1 changed the default `gps_ublox_nav_hz` from 10 → **8 Hz** (more constellations tracked = better accuracy on M8/M9/M10). The M10 preset already sets sensible values — no manual change needed.
3. Take the aircraft **outside**, antenna to the sky, prop off, and wait for the first fix (cold start can take a few minutes).

**✅ How to verify:** The **GPS** tab (or OSD sat count) reaches a **3D fix with a healthy sat count (target ≥ 8–10)** and a stable position; home sets. Only now consider assigning **RTH / Loiter** to a spare mode window (optional — a maiden is fine in Manual/Angle without them).

**Checkpoint 11:** M10 GPS preset applied and auto-detected; 3D fix acquired outdoors; sat count stable.

## Phase 12: Control Directions, Throws & Advanced Mixes

### 12.1 Direction check — MANUAL mode (view from behind, prop off)
Confirm against the airframe manual (*Control Surface Direction, p.12*):
- **Roll stick right →** right aileron **UP**, left aileron **DOWN** (banks right).
- **Pitch stick back →** elevator **UP** (pitches up).
- **Yaw stick right →** rudder **RIGHT** (yaws right).

Any surface reversed → fix it **in INAV** (Outputs/Mixer servo **direction**), **not** in EdgeTX.

### 12.2 Direction check — self-leveling (ANGLE mode)
Switch to **Angle**, lift the plane, tilt it:
- **Right wing down →** ailerons move to **roll left** (right aileron **DOWN**) to correct.
- **Nose down →** elevator moves **UP** to correct.

> [!WARNING]
> A reversed manual surface and a reversed gyro correction are **two different faults.** If stabilization corrects the wrong way, the plane flips into the ground on takeoff. **Both** sub-checks must pass.

### 12.3 Control throws (starting points)
From the airframe manual (*Dual Rates & Control Throws*), set via INAV **Outputs** endpoints (rates/expo in the INAV **PID/Rates** profile — **not** EdgeTX):

| Surface | High rate | Low rate | Expo |
| :--- | :--- | :--- | :--- |
| Aileron | ±33 mm | ±25 mm | ~10% hi / 5% lo |
| Elevator | ±20 mm | ±15 mm | ~10% hi / 5% lo |
| Rudder | ±30 mm | ±20 mm | ~10% hi / 5% lo |
| Flaps | Half ▼20 mm | Full ▼35 mm | — |

**Starting points, not facts** — trim after the maiden.

### 12.4 Flaps + down-elevator compensation (CH6) — full walkthrough
The flap servo rule (S7 ← **RC Channel 6**) already exists from Phase 8.3. Now set its direction, its three positions, and the pitch compensation. *(Method follows the INAV servo mixer; see [INAV Fixed-Wing Guide](https://github.com/iNavFlight/inav/wiki/Fixed-Wing-Guide) and [mrd-rc "Adding Flaps in iNav"](https://www.mrd-rc.com/tutorials-tools-and-testing/flight-controller-therapy/adding-flaps-in-inav-the-best-way/).)*

1. **Direction & one-way travel:** Flip `SE` to *flaps up* and confirm the surfaces sit **faired/neutral**; flip to *full* and confirm they go **down**, not up. If reversed, flip the sign of the flap rule's **weight** (e.g., +100 → −100). Flaps should deploy in **one direction only** (down); if your CH6 output swings both ways, use a radio curve on CH6 that outputs neutral at "up" and full at "down."
2. **Set the three throws** at the flap servo output (endpoints), matching the airframe manual: **Up = 0 mm**, **Half ≈ 20 mm down**, **Full ≈ 35 mm down**. The 3-position switch (1000/1500/2000 µs) selects them.
3. **Down-elevator compensation:** deploying flaps makes the nose balloon. Add a **second rule on the Elevator servo** with input **RC Channel 6** and a **small negative (down) weight**, so elevator adds down-trim as flaps extend. Start at the airframe manual's guidance: **~16% at half, ~30% at full** of the flap throw.
   - **Refinement (recommended):** in **Angle/Horizon** the FC already holds pitch, so the comp is only needed in **Manual**. Gate the comp rule to Manual with a **Logic Condition** (e.g., "flight mode = Manual") on that mixer row, so it doesn't double-compensate in stabilised modes.

**✅ How to verify:** Flip `SE` through up / half / full → flaps sit faired / ~20 mm / ~35 mm **down**; in Manual, the elevator adds a touch of **down** as flaps deploy (and does *not* in Angle if you gated it). Both flap surfaces move together and symmetrically (Y-harness).

### 12.5 Aileron differential (INAV-side)
- **What:** the up-going aileron travels farther than the down-going one, to cancel adverse yaw.
- **Do:** on the S3/S4 aileron outputs, set the throw **asymmetrically** — more travel in the **up** direction than **down** (via the output Min/Mid/Max so up ≈100% and down ≈60–70%). Apply the same asymmetry to both ailerons (mirrored) so left and right match.
- **Trade-off:** cleaner turns (less yaw), slight loss of peak roll rate. Start subtle; tune after the maiden.

### 12.6 Flaperons (INAV-side, optional)
- **What:** both ailerons droop **down** with the flaps for extra low-speed lift.
- **Do:** add a rule to **each aileron output** (S3 and S4) with input **RC Channel 6** and a **small same-direction (down) weight** (~30% of flap throw) so both ailerons droop together while still mixing roll on top. (INAV also has a dedicated flaperon feature; the servo-mixer method above is explicit and version-stable.)
- **Watch the travel budget:** each aileron already spends ~100% on roll — added droop shares that budget, so keep droop **modest** and confirm the surface never binds at combined roll+droop extremes.
- **Trade-off:** shorter landings but reduced roll authority and higher tip-stall risk in gusts. Keep small for the maiden.

### 12.7 Spoilerons (INAV-side, optional)
- **What:** both ailerons raise **up** together on a switch to spoil lift for a steeper, slower approach.
- **Do:** same idea as flaperons but with an **up** (opposite-sign) offset added to S3/S4 from a spare AUX channel.
- **Trade-off:** excellent glide-path control but momentarily reduces roll authority while deployed. **Do not** put flaperons and spoilerons on the same switch — they fight for the same travel.

> [!NOTE]
> **Reverse thrust is not available and is intentionally omitted.** The Avian's twelve stick-programmable parameters (Aircraft Type, Brake Type, Brake Force, Voltage-Cutoff Type, LiPo Cells, Cutoff Voltage, BEC Voltage, Start-Up Mode, Timing, Motor Rotation, Freewheel, Factory Reset) contain **no reverse/3D mode** — Brake Type is only Disabled/Normal/Proportional, and Motor Rotation CW/CCW is a one-time spin-direction fix (*Avian manual*). Reverse exists only via Spektrum Smart-Throttle forward programming (needs a Spektrum Smart receiver this build lacks). **For a shorter rollout, program Proportional brake** on the Avian — it works over plain PWM.

**Checkpoint 12:** Both direction sub-checks pass (manual *and* gyro); throws set; flaps + comp on CH6; any differential/flaperon/spoileron mixes are INAV-side with EdgeTX CH1–4 still at 100%.

---

# PART G · SAFETY & FLIGHT

## Phase 13: ESC Calibration, Disarm, Failsafe & Link Checks

**Prop OFF for all of Phase 13.**

### 13.1 ESC throttle-endpoint calibration
Teach the Avian INAV's 1000–2000 µs range (*Avian manual, ESC/Radio Calibration*):
1. In INAV **Outputs**, confirm the motor (S1) idles at the disarmed **min** and reaches **2000 µs** at full throttle.
2. ESC learn sequence: **full throttle first**, then connect battery → three ascending tones → two short tones (high point accepted) → within 5 s move to **throttle low** → tones report cell count → one long tone = done.
3. Set Avian parameters (stick programming or SPMXCA200 box): **Aircraft Type = Airplane** (motor starts at ≥5% throttle), sensible LiPo-cell/cutoff. BEC voltage is irrelevant (BEC wire disconnected).

> [!NOTE]
> The Avian has its **own throttle-signal-loss cutoff (>0.25 s → motor off)** and thermal limits (reduces power at 110 °C, won't start above 70 °C). This **backstops** INAV failsafe — it does not replace it.

### 13.2 Arm / disarm / throttle-cut
1. **CH5 low = Disarmed** and INAV refuses to spin the motor.
2. **CH5 high = Armed** only when throttle is low and the link is good.
3. Practice a reliable **disarm** (CH5 low). **You will disarm before the prop goes on in Phase 15.**

**✅ How to verify:** OSD shows DISARMED/ARMED correctly; a disarmed throttle command produces no motor output.

### 13.3 INAV failsafe configuration (INAV 9 Failsafe tab)
1. **ELRS/TX side first:** set the ExpressLRS failsafe to **"Cut" (no pulses)** so INAV actually *sees* RX loss — do **not** use "hold/last position." (Set in the ELRS Lua / receiver config.)
2. **INAV Failsafe tab → Failsafe Procedure:** for the maiden choose **`LAND`** (fixed-wing controlled descent — throttle to the configured setting, surfaces to a gentle glide/turn) or **`DROP`** (motor off). Choose **`RTH`** only after you have a **verified, reliable GPS fix** and have already flown the plane.
3. Set the **failsafe delay / guard time** short (≈0.5–1 s) and confirm the Stage-1 (throttle) behavior.
4. Ensure **arming is blocked while the RX is in failsafe** — INAV will not arm without a valid link.

### 13.4 Failsafe bench test (mandatory — prop OFF)
1. Prop **off**, battery in, armed on the bench.
2. **Power off the transmitter.** Observe:
   - Motor output commands **minimum / off**.
   - Surfaces move to the configured failsafe attitude.
   - INAV reports **RX LOSS / FAILSAFE** and **disarms** per your setting.
3. Power the TX back on; confirm recovery and that you must **re-arm deliberately**.

> [!WARNING]
> A failsafe that is only *configured* but never *observed* is not a failsafe. Do not skip this physical test.

### 13.5 ELRS link / range check & arming block
1. **OSD/telemetry:** watch **LQ (Link Quality)** and **RSSI dBm** — ~100% LQ at rest beside the model.
2. **Walk test:** a helper watches LQ while you walk ~50–100 m; LQ stays high and recovers. A deliberate low-power range check (10–25 mW) shows your margin.
3. Confirm **arming is blocked on a poor/absent link** — INAV won't arm in RX-loss.

**Checkpoint 13:** ESC calibrated (1000–2000 µs, Aircraft Type = Airplane); reliable disarm; **TX-off → motor min + failsafe attitude + auto-disarm** confirmed on the bench; LQ/RSSI healthy and readable in the goggles; arming blocked without a good link.

## Phase 14: Center of Gravity Validation

CG is the single most important pre-flight number. Get it wrong aft and the plane is uncontrollable; slightly nose-heavy is safe.

> [!IMPORTANT]
> **Install the battery and hatch, but do NOT arm the ESC while checking CG** (*airframe manual p.13*).

1. **Mark the datum:** **60 mm ± 5 mm behind the wing leading edge at the root** (where the wing meets the fuselage), on both wings, **slats off** (this guide's baseline). Mark it on the underside so you can see it inverted. <!-- PHOTO: CG mark 60 mm behind LE at wing root -->
2. **Set the aircraft up as it will fly:** battery installed and strapped, hatch/canopy on, prop on but **disarmed** (or prop off and note it's a few grams light at the nose), all electronics mounted.
3. **Balance it:** flip the plane **upside-down** and support it on two fingertips (or a balance stand) exactly at the 60 mm marks.
4. **Read the attitude:** the plane should hang **level to slightly nose-down**. 
   - Tail hangs down (tail-heavy) → **slide the battery forward** and re-check. Aft CG is dangerous — never fly it tail-heavy.
   - Steep nose-down (very nose-heavy) → slide the battery aft slightly, staying within 55–60 mm.
5. **Lock it in:** mark the final battery position on the tray so it's repeatable every flight.

**✅ How to verify:** At the 60 mm (±5) point the aircraft balances level-to-slightly-nose-down with the flight battery and hatch installed; the battery position is marked for repeatability.

**Checkpoint 14:** CG within 55–65 mm, slightly nose-down, battery position marked.

## Phase 15: Pre-Flight Go/No-Go & Maiden Flight

### 15.1 Pre-Flight Go/No-Go Checklist
Run every line. **Any "no" = do not fly.**

- [ ] **CG** at 60 mm ± 5 mm (battery + hatch on, disarmed), slightly nose-down; battery position marked.
- [ ] **Manual directions** correct: roll-right → RA up/LA down; pitch-back → elevator up; yaw-right → rudder right.
- [ ] **Self-leveling (Angle)** corrections go the **right** way in both roll and pitch.
- [ ] **Throws** at starting points; surfaces centered at neutral; horns clear foam; linkages tight (thread-locked).
- [ ] **Vx = 6.0 V** confirmed on S3/S4 (and S5–S7); servos smooth, no buzzing at endpoints (⚠️ VERIFY #1).
- [ ] **ESC** calibrated (1000–2000 µs), Aircraft Type = Airplane; **red BEC wire disconnected**; motor direction correct (verified prop-off).
- [ ] **Battery** charged, secured with straps; XT60 (battery ↔ FC pigtail) seated; ESC power leads soldered to the FC (ESC = Avian 60A SPMXAE1060).
- [ ] **Link:** ELRS bound; LQ ~100% / RSSI healthy; arming blocked without link.
- [ ] **Failsafe bench-tested:** TX-off → motor min + failsafe attitude + disarm.
- [ ] **GPS** 3D fix if using GPS modes (optional for maiden).
- [ ] **OSD** live (voltage, LQ, home, altitude).
- [ ] **FC orientation** verified in the artificial horizon (level = level).
- [ ] **Airframe:** wing screws tight, tail secure, gear firm, hatch latched, no loose wires.
- [ ] **DISARM (CH5 low), then install the prop** (embossed numbers forward), tighten the nut, secure the spinner. Never install the prop armed.
- [ ] **Field:** range/walk check passed; area clear of people; wind acceptable; you're flying into the wind.

### 15.2 Maiden Flight
1. **Mode:** launch in **Angle (self-leveling)** — it forgives trim errors. Save **Manual** for after it's trimmed.
2. **Arm** (CH5) only with throttle low and LQ good. Announce "armed" and keep clear of the prop.
3. **Takeoff (ROG):** into the wind, low rate. ~¾ throttle, a touch of **half flaps**, steer with rudder, gentle back-elevator to lift off. (Hand-launch, if used: level, firm, slightly nose-up, near-full throttle.)
4. **Climb to a safe altitude (2–3 mistakes high)** before doing anything else.
5. **Trim** at ~¾ throttle, flaps up: remove roll/pitch drift with small inputs (prefer INAV sub-trim/board-side later; keep the radio linear).
6. **CG feel:** needs constant up-elevator and feels sluggish → a bit nose-heavy (safe); twitchy/porpoising in pitch → tail-heavy → **land and move the battery forward.**
7. **Watch:** LQ/RSSI, pack voltage/mAh, motor temp behavior, any surface flutter. Keep it close and upwind.
8. **Abort/recovery:** if it feels wrong — **reduce throttle, wings level, gentle climb, return.** On a link scare, failsafe will drop the motor and level the plane; don't fight it into the ground.
9. **Landing:** into the wind, high-rate elevator available, deploy flaps for a slower approach, carry a little throttle, flare gently, hold slight up-elevator on rollout. Go around if the approach is ugly.
10. **Post-flight:** **disconnect the battery first**, check servo/motor/ESC temps by hand, review OSD/DVR, log trims and final CG for next time.

**Checkpoint 15:** A trimmed, controllable aircraft that arms/disarms reliably, fails safe on link loss, and lands intact. Refine throws, differential, flaperons, and PID/rates on later flights.

---

## Remaining VERIFY Flag (close by bench measurement)

One item can only be closed by measuring *your* board — everything else in this guide is verifiable with the step-level ✅ checks above.

- ⚠️ **VERIFY #1 — S3/S4 Vx reading:** With the Vx BEC live (battery in, **prop off**, Phase 9.6), the **S3/S4 `+` pads must read 6.0 V** (and S5–S7 too). Confirms the ailerons sit on the Vx rail and the Vx2→Vx bridge worked. *How to close it:* multimeter DC-volts, black probe on a servo `−`/ground pad, red probe on the S3 then S4 `+` pad → expect 6.0 V.

**Resolved:**
- ✅ **VERIFY #2 — ESC identity (CLOSED):** The airframe manual (p.3) confirms the ESC is a **Spektrum Avian 60A Brushless Smart ESC, 3S–6S, stock IC3 (SPMXAE1060)**. On this build its power leads are soldered directly to the FC (the single XT60 is the battery ↔ FC pigtail). No bench check outstanding.
