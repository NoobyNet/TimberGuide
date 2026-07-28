# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with content in this repository.

## Project Overview

TimberGuide is a technical build guide for converting an E-Flite Turbo Timber Evolution 1.5m to open-source flight hardware (INAV + ExpressLRS + DJI FPV). It is a documentation-only repository — no software build system, tests, or CI.

**The deliverable is followed by a human working on a real aircraft.** A wrong pin, an inverted axis, a missing failsafe, or an over-specified voltage can destroy hardware or crash the plane. Correctness and safe ordering outrank completeness or polish. When a detail cannot be verified, flag it — never assert a confident guess.

## Committed Version Stack (ALL responses must be version-specific)

**Every response, edit, and step in this repo must be specific to the exact versions below.** Do not give generic or "any-version" instructions where the software behaves differently across versions — anchor menu paths, CLI syntax, peripheral names, defaults, and screenshots-in-prose to these versions, and cite the matching official docs. If the user later states a different version, update this block first, then propagate the change to every affected step and note it.

| Component | Committed version | Notes |
| :--- | :--- | :--- |
| **INAV firmware** | **9.1.1** | Target `MATEKF405SE` (unchanged for 9.x). Min 7.1; never 6.x/7.0 (sensor-detection). |
| **INAV Configurator** | **9.x** (match firmware major) | Menu/label drift is real — confirm labels in this build and cite [9.0](https://github.com/iNavFlight/inav/wiki/9.0.0-Release-Notes) / [9.1](https://github.com/iNavFlight/inav/releases/tag/9.1.0) release notes. |
| **EdgeTX** | **2.8+** | Boxer radio. |
| **ExpressLRS** | **v3** | RP3 V2 receiver + Boxer internal module. |
| **DJI** | O4 Air Unit + Goggles N3 | INAV OSD via `VTX (MSP + DisplayPort)` peripheral + DJI HD video system. |

**Version-sensitive facts that MUST be tied to INAV 9.1.1 (confirmed for 9.x):**
- **Flexible motor/servo output allocation (9.0):** the preset may assign functions to different physical outputs than older INAV. Always verify/assign function→output in the **Outputs** tab, prop-off, before first power-up.
- **DJI OSD:** set the O4 UART **Peripheral = `VTX (MSP + DisplayPort)`** (NOT the plain MSP toggle) + OSD **Video System** = DJI HD (`DJIHDCOMPAT`, `DJI43COMPAT` fallback).
- **GPS (9.1):** use the **GPS preset system with M8/M9/M10 auto-detection** → M10 preset for the M100; default `gps_ublox_nav_hz` is now **8 Hz**.
- **Failsafe:** INAV Failsafe **Procedure** = `LAND` / `DROP` / `RTH` (RTH only after a verified fix).

## Repository Structure

- **`Turbo_Timber_ELRS_Master_Build_Guide.md`** — 15-phase start-to-finish How-To build guide (transmitter setup → airframe assembly → wiring → component mounting → INAV config → CG → maiden flight)
- **`Turbo_Timber_ELRS_Build_Log.md`** — Technical build diary documenting problems encountered and solutions
- **`AGENTS.md`** — Component map of all electronic subsystems and their interconnections
- **`manuals/`** — PDF reference manuals (aircraft, FC, servo, receiver, ESC). **Read these before writing any step whose value depends on a hardware spec (CG, servo voltage, ESC programming, BEC limits, RX pinout). Cite the specific manual.**

## Source-of-Truth Precedence (read before resolving any conflict)

When documents disagree, resolve in this order and make the winning value consistent everywhere:

1. **Official manufacturer docs / firmware docs** (files in `manuals/`, MATEK/INAV/ExpressLRS/Spektrum/DJI official pages) — highest authority for any hardware or firmware fact.
2. **`AGENTS.md`** — the canonical component + interconnect map for *this* build.
3. **`Turbo_Timber_ELRS_Master_Build_Guide.md`** and **`Turbo_Timber_ELRS_Build_Log.md`** — procedural detail, but subordinate to the two above for factual claims.

Do not silently pick one side of a contradiction. Reconcile it, apply the corrected value to all files, and note the change.

## Accuracy Guardrails (the VERIFY protocol)

These override the instinct to sound complete or confident.

> **RULE 0 — NO FABRICATION OF HARDWARE FACTS (non-negotiable).** Do NOT invent, guess, infer, or "reason out" any physical hardware fact: pad names, pad locations, jumper/solder-bridge mechanisms, silkscreen labels, board layout, pinouts, wiring, connector types, default states, or where a component sits relative to another. **Every such fact must come from one of exactly two sources: (a) the module's official documentation/manual (a file in `manuals/` or the manufacturer's official product page), or (b) directly viewing the module's layout / pinout / wiring diagram in that official documentation.** Your own memory, pattern-matching from "similar boards," or what *sounds* right are **not** acceptable sources. If a fact is not in the documentation and cannot be read off the official layout diagram, you MUST NOT state it — instead flag it (`⚠️ VERIFY: <claim> — <exact doc/diagram to check>`) or ask the user to read it off the physical board. A plausible-sounding invention about physical hardware is a defect, not a helpful detail. **Concrete example of the failure to never repeat:** inventing a "`5V` / mid / `6V`/`7V2` voltage jumper next to the `Vx/Vx2` pads with a factory `5V` bridge to wipe away." The real MATEK F405-WING-V2 has **two separate solder pads (`6V`, `7.2`) elsewhere on the board, defaulting to 5V with neither bridged** — the fabricated version would have sent the builder to remove a bridge that does not exist. Confidence is not a source; documentation is.

1. **Never invent version-specific details; anchor them to the Committed Version Stack.** INAV CLI syntax, `resource`/timer/DMA and mixer/`smix`/servo assignments, output allocation, sensor scales, INAV Configurator menu paths, EdgeTX menu paths, and ELRS packet rates / bind methods change between versions. Write every such detail **for INAV 9.1.1 / Configurator 9.x / EdgeTX 2.8+ / ELRS v3** (see the Committed Version Stack) and cite the matching doc — or, if it genuinely can't be confirmed, mark it:
   `⚠️ VERIFY: <claim> — <where to confirm it (manual/official page/CLI `help`)>`.
2. **Never assert wiring, pinouts, pad labels, pad locations, jumper/bridge mechanisms, board layout, or which rail powers a pad** unless it is in `AGENTS.md`, the module's manual/official product page, or a cited pinout/layout diagram (see RULE 0). If unknown, emit a `⚠️ VERIFY` note pointing to the specific official doc/diagram — or ask the user to inspect the physical board — rather than describing it from memory.
3. **Prefer official sources and cite the page** when a step depends on it:
   - MATEK F405-WING-V2: https://www.mateksys.com/?portfolio=f405-wing-v2
   - INAV: https://github.com/iNavFlight/inav/wiki and in-app CLI `help`
   - ExpressLRS: https://www.expresslrs.org/
   - EdgeTX: https://edgetx.gitbook.io/ (+ Boxer manual)
   - Spektrum Avian ESC + Airframe: official product pages / `manuals/`
4. **State assumptions inline** ("assuming ailerons on S3/S4…").
5. **Label starting points as starting points** — CG, PID/rates, servo endpoints, packet rate are tuning starting points, not facts.
6. **A flagged gap is useful; a confident wrong command is dangerous.**

## Board-Specific Known Issues Ledger (MATEK F405-WING-V2)

Carry these forward in every relevant step. Do not "clean them up" into simpler-but-wrong claims.

- **INAV version (PINNED — 9.1.1):** The V2 uses ICM42688-P gyro + DPS310 baro. Older `MATEKF405SE` builds (6.0/7.0) failed to recognize them (connect-then-drop). This build is **pinned to INAV 9.1.1** (target `MATEKF405SE`; min 7.1). In CLI `status`, ICM42688-P may display as `ICM42605` (shared driver) — this is normal, not a fault. Treat first-flash sensor detection as a checkpoint step (confirm gyro+baro in the Setup tab), not a `⚠️ VERIFY` flag — the only remaining open VERIFY flag is the S3/S4 Vx reading. (VERIFY #2, ESC identity, is now RESOLVED — see below.)
- **Servo power rail (CONFIRMED — MATEK F405-WING-V2 spec):** The `Vx2` pads on the **S5–S9** rails are dead pins; bridge `Vx2`→`Vx` to power S5–S9 from the built-in Vx BEC. **S3/S4 (ailerons) are on the Vx rail by default and do NOT need the bridge** — only S5–S9 do. Confirm before flight with a multimeter: with the Vx BEC active (battery in, prop off), the S3/S4 "+" pads read the set Vx voltage. (Source: mateksys.com F405-WING-V2 page; corroborated by F405-WMN/WSE family manuals showing S3–S6 servos on the Vx rail.)
- **ESC BEC vs Vx conflict (CONFIRMED — do not omit):** MATEK warns *do not connect the ESC's onboard BEC output (red wire) to the Vx pad*, and the Avian manual independently warns not to feed the FC/RC rail from a second source while the ESC's throttle lead is powering it — same hazard from both sides. The Avian 60A ESC's throttle lead carries its BEC (6V/7.2V), and that lead goes to S1. Run **only signal + ground** from the ESC to S1; leave the ESC's red (+) wire disconnected so its BEC cannot backfeed against the Vx BEC (a power-rail conflict in the same family as the original servo meltdown). This step must appear in the guide.
- **Servo voltage (COMMITTED — 6.0V):** This build is **committed to Vx = 6.0V across all docs.** The MG90S datasheet confirms 4.8–6.0V (dead band 5µs, ~1.5ms neutral); the stock aileron/elevator/rudder/flap servos are Spektrum SPMSA370 9g metal-gear digital and are also rated to 6.0V. **Mechanism (CONFIRMED — mateksys.com F405-WING-V2 spec):** the Vx BEC is **5V by default**, raised by bridging **one** of two solder pads labeled **`6V`** or **`7.2`** (`7V2`). There is **no `5V` pad and no factory bridge to remove** (5V = neither pad bridged), and these voltage pads are a **separate feature from the `Vx2`→`Vx` servo-rail bridge** and are **NOT adjacent to the servo rails** — identify them by silkscreen. For this build, **bridge only the `6V` pad; leave `7.2` open.** **Never bridge `7.2`** — it will cook the MG90S. (Also: input must be > Vx+1V for stable output — 4S satisfies this.)
- **Board power pads (CONFIRMED — MATEK official pinout / board photo):** Battery & ESC power pads are silkscreen **`+` / `−`** (marked `BAT/ESC`), input **9–30V DC (3–6S)**; onboard current sensor is a **0.25mR shunt, 100A continuous / 220A peak**. The **video BEC is 9V by default; its select pad is labeled `12V`** (bridge = 12V) — leave `12V` OPEN for the O4's 9V. (The Vx servo-voltage pads are the separate `6V`/`7.2` pads — see the servo-voltage entry.) Do not invent pad labels/locations beyond these; read them off the MATEK pinout or the board.
- **CRSF vs SoftSerial on TX2:** SoftSerial is enabled on the TX2 pad by default (for SmartPort). With the RP3 running **CRSF on UART2**, SoftSerial/CPU-serial must be disabled in INAV, or the link misbehaves. Keep this as an explicit rule with its reason, not a silent step.
- **Sensor scales:** INAV current-sensor scale = **150** (**CONFIRMED — mateksys.com F405-WING-V2 spec**, for the V2's 220A sensor). INAV battery voltage divider scale = **1100** (this is the INAV `MATEKF405SE` **target default**, not separately listed on the MATEK page — keep it but trim against a known voltage). Guard: the *original* F405-WING (v1) used current scale **317**, not 150 — do not copy scale values from any older F405-WING reference.
- **Avian reverse thrust (RESOLVED — not available; do not include):** The real Spektrum Avian manual lists the ESC's twelve programmable parameters (Aircraft Type, Brake Type, Brake Force, Voltage-Cutoff Type, LiPo Cells, Cutoff Voltage, BEC Voltage, Start-Up Mode, Timing, Motor Rotation CW/CCW, Freewheel, Factory Reset). **There is NO reverse/bidirectional/3D throttle mode.** Brake Type is only Disabled / Normal / Proportional (braking, not reverse); Motor Rotation CW/CCW is a one-time spin-direction fix, not in-flight reverse. Reverse thrust exists only through the Spektrum TX's Smart-Throttle forward-programming ("Avian Prog"), which needs a Spektrum Smart receiver — this build has none. So on INAV/ELRS/PWM, reverse is impossible. **Delete the reverse-thrust phase (Phase 10.3) and the S8 wire.** Achievable STOL-rollout alternative to offer instead: program **Proportional brake** (or Normal brake + Brake Force 1–7) via stick or SPMXCA200 box — this works over plain PWM.

## Confirmed Component Wiring & Specs (from `manuals/` — use these verbatim)

These are settled against the uploaded manuals. Use them as-is; do not re-flag.

- **RP3 receiver → UART2 (CRSF):** RP3 pads are R(RX)/T(TX)/5V/GND, 5V input, ExpressLRS v3, CRSF. Serial crosses: RP3 **T → FC RX2**, RP3 **R → FC TX2**, 5V→5V, GND→G. Bind via binding phrase, or traditional: power TX off, power-cycle RX 3× → double-blink = bind mode → BIND in the ELRS Lua.
- **HGLRC M100 GPS → UART3 (UBLOX 115200):** This module is **GPS-only — no magnetometer/compass**, so there is NO compass/I2C wiring (do not invent one; INAV runs without a compass or with an external mag only if one is added later). Pads: RX/TX/5V/GND (+PPS, unused). Crosses: GPS **TX → FC RX3**, GPS **RX → FC TX3**, 5V→5V (FC 5V BEC), GND→G. Mount **antenna facing up**, away from power leads.
- **DJI O4 Air Unit → UART1 (MSP DisplayPort):** 3-in-1 cable is 6 wires: Red=VCC, Black=GND(power), White=air-unit RX, Grey=air-unit TX, Brown=GND(signal), Yellow=SBUS. Serial crosses (White/Grey correction now APPLIED in guide + AGENTS): **Grey (O4 TX) → FC RX1**, **White (O4 RX) → FC TX1**, Red→video BEC (9V default; `12V` select-pad left OPEN), Black+Brown→G. **Yellow SBUS is UNUSED here** (RC comes from ELRS, not the O4) — insulate it. **INAV 9 OSD setup:** on the O4 UART set **Peripheral = `VTX (MSP + DisplayPort)`** (do NOT flip the plain MSP toggle), then OSD **Video System** = DJI HD (`DJIHDCOMPAT`; `DJI43COMPAT` fallback). Input range (non-Pro O4) is 3.7–13.2V, so the 9V BEC is correct; O4 needs ≥10W BEC and the Matek 9V/2A (18W) satisfies it.
- **Power path (FC is the hub — CONFIRMED design):** The MATEK `+`/`−` pads are the **BAT/ESC** power pads. Wiring: **battery (female XT60) → a male-XT60 pigtail soldered to the FC BAT/ESC pads → ESC power leads soldered directly to the same pads** (the build's only XT60 is the battery ↔ FC pigtail). The ESC leg must flow through the FC's 0.25mR shunt so the FC current sensor (scale 150) measures motor current (the FC's own BEC draw taps at BAT+ and isn't included). **Never run the battery straight to the ESC** (bypasses the shunt → current/mAh read ~0). This is the single high-current connector in the build. The ESC's THIN throttle lead is separate — see below.
- **Avian ESC throttle lead → S1:** standard 3-pin servo connector — Signal / BEC+ (center pin) / BEC− (typical colors signal white/orange, + red, − brown/black, but identify by connector position, not color). Wire **Signal → S1 signal, ground → S1 ground, and LEAVE the center BEC+ wire disconnected** (Avian 60A BEC is 6V/7.2V — at/above the 6V-max MG90S; must not backfeed the Vx rail). Operational facts to build into the guide, from the Avian manual: set **Aircraft Type = Airplane** (motor starts at ≥5% throttle); calibrate throttle endpoints (TX full-throttle first, then connect battery, then throttle low within 5s) so the ESC learns INAV's 1000–2000µs range; the ESC has its **own throttle-signal-loss cutoff (>0.25s → motor off)**, which backstops INAV failsafe; thermal protection reduces power at 110°C and blocks start above 70°C. With a plain PWM signal (this build), the ESC runs normally but sends **no Smart telemetry** — RPM/current/voltage over the throttle wire needs a Spektrum Smart receiver, which this build doesn't have (use the FC's own current/voltage sensing instead).
- **Airframe (Turbo Timber Evolution 1.5m):** CG = **60mm ± 5mm behind the wing leading edge at the root** (slats off), checked with battery + hatch on and ESC **not** armed. Motor BL10 800Kv, **14 poles** (telemetry pole count = 14). Control-throw starting points (INAV endpoints/rates): aileron ±33mm high / ±25mm low, elevator ±20/±15, rudder ±30/±20; flaps 20mm (half)/35mm (full) with ~16%/30% down-elevator compensation; expo ~10% high / 5% low. Directions (viewed from rear): roll-right → right aileron up / left down; pitch-back → elevator up; yaw-right → rudder right.

## Verify Against the Physical Hardware — RESOLVED

- **ESC identity (RESOLVED — airframe manual p.3):** the stock ESC is a **Spektrum Avian 60A Brushless Smart ESC, 3S–6S, IC3 connector (SPMXAE1060)**; on this build its IC3 is removed and its power leads are **soldered directly to the FC BAT/ESC pads**. The earlier "80A" note was wrong — go by the `SPMXAE1060` case label. 4S is within the 60A's 3–6S range; the build log measured ~50–55A full-throttle (near the 60A continuous rating — mind current headroom, but no wiring/config change: ESC BEC stays disconnected). This closed the former VERIFY #2; the only bench item left open is the S3/S4 Vx reading (VERIFY #1).
- **Battery/ESC connector (RESOLVED):** stock airframe uses **IC3**. This build: **battery on a female XT60 → male-XT60 FC pigtail; ESC power leads soldered directly to the FC** (its IC3 removed). One XT60 total. (Ignore any IC5 reference from other Avian datasheets — this is the 60A/IC3 model.)

## Hard Safety Rules (learned from the build log — non-negotiable)

- **CH5/AUX1 is the ELRS binary ARM channel only.** Never map servos or analog controls to CH5. (Mapping flaps to a CH5-driven pin caused the original servo meltdown.)
- **Ailerons run independent lines**, bypassing the factory shared wing Y-bus, to avoid the shared-rail thermal overload that destroyed the stock servos.
- **Propeller OFF** for all bench config and any step that can spin the motor.
- **DJI O4 power comes only from the dedicated video BEC pad**, never raw VBAT (spike risk). That BEC is **9V by default; the select pad is labeled `12V` (bridge = 12V) — leave `12V` OPEN for 9V** (confirmed by board photo). O4 input range 3.7–13.2V (`manuals/`), so 9V is correct.
- **One battery wire cut/soldered at a time** during connector work (never both leads bare simultaneously).

## Required Content the Guide Must Include (currently missing/thin)

The guide must reach a *safe* test flight, so it must contain:

- **INAV failsafe configuration AND a bench test of it** (verify actual motor/surface behavior on signal loss). Set failsafe on both INAV and the TX side.
- **ELRS range/link-stats check** and confirmation that arming is blocked on a poor link.
- **Arm/disarm verification** and a reliable disarm before any prop-on power-up.
- **Pre-flight go/no-go checklist** (CG in range, directions correct in both manual and self-leveling, control throws, battery, link, failsafe).
- **Maiden-flight procedure**: launch/trim/CG-feel guidance, what to watch, abort/recovery.

## Key Hardware Architecture

**Flight Controller**: MATEKSYS F405-WING-V2 running **INAV 9.1.1** (target `MATEKF405SE` — see Committed Version Stack).

Power path: battery (female XT60) → male-XT60 pigtail soldered to the FC `+`/`−` (BAT/ESC) pads → ESC power leads on the same pads (FC is the hub; motor current runs through the FC current shunt). ESC signal is separate on S1.

Servo outputs: S1=ESC (throttle signal only), S3=Right Aileron, S4=Left Aileron, S5=Elevator, S6=Rudder, S7=Flaps (S2/S8 spare).

Serial ports: UART1=DJI O4 (MSP DisplayPort; O4 Grey→RX1, O4 White→TX1), UART2=RP3 receiver (CRSF), UART3=GPS (UBLOX 115200, no compass).

Power rails: 5V BEC (electronics), Vx BEC (servos — 6.0V), video BEC (DJI O4 — 9V default, `12V` pad left open).

Radio channels: CH1–4 sticks, CH5 ARM switch, CH6 flaps (3-pos), CH7 flight mode (3-pos).

## Editing Conventions

- Build guide phases are numbered sequentially (Phase 1–15); maintain this structure when adding content.
- **Pin mappings, UART assignments, channel maps, servo voltage, sensor scales, and the committed software versions must stay identical across all four documents** (guide, build log, AGENTS.md, CLAUDE.md). A change in one is a change in all.
- **Keep every software instruction version-specific** to the Committed Version Stack; when a version changes, update that block first, then propagate.
- Use precise technical language — include units (µs, mAh, AWG, °C, mm) and specific part numbers.
- Document failure modes and safety warnings inline where relevant.
- When you change a factual value to reconcile a conflict, note what changed and why (and cite the source that settled it).