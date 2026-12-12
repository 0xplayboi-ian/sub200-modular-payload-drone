# Final Configuration Sheet (Step 1: Lock the Configuration)

Status: **draft for review**, December 12, 2026. Operating site: Alamosa, CO (~7,540 ft).

This sheet records the configuration choices for the first build and the problems found while checking that the repository's parts, wiring and firmware files work together. Step 2 (sourcing) uses this sheet as its input.

## 1. Locked choices

| Decision | Choice | Why |
| :--- | :--- | :--- |
| Firmware | **INAV 8.x** | The board's flash is too small for the full ArduPilot feature set, and only INAV can use both spare pads as servo outputs (see §2.1). |
| Build order | **Drone + Pod P (passive carry pod) first**, then Pod A (drop), then Pod B (winch + magnet) | ian's choice (Dec 12): the first module just holds the payload; it is loaded and unloaded by hand with the drone disarmed. No servo, no wiring, no firmware changes, so the drone can fly payloads before the CC/LED pad test is done. |
| Battery | GNB 1100 mAh 4S LiHV XT30 (88 g confirmed by the seller) | Keeps the weight in the guide's math. |
| Landing gear | 75 mm printed legs (unchanged) | |
| Pod power | **Add a separate 5 V 3 A BEC for the belly connector** (about $5; can wait until Pod A, since Pod P has no electronics) | A stalled MG90S or FS90R can pull over 1 A. Keeping it off the flight controller's 5 V rail avoids brownouts and servo noise near the gyro and GPS. |

## 0. Hard limit: under 250 g takeoff weight (ian, Dec 12)

The FAA counts **everything that takes off**: drone, battery, pod and payload. Under 250 g, a **recreational** flyer needs no registration and no Remote ID (still take the free TRUST test and follow the recreational rules). Under Part 107 every drone must be registered and broadcast Remote ID whatever it weighs, so this only works flying recreationally. A §107.31 BVLOS waiver is a Part 107 tool, so step 4 is off the table for this build.

**Changes from the repo design to get there:** 4S 650 mAh pack instead of 1100 mAh, short 35 mm legs instead of 75 mm (Pod P is only ~25 mm deep), no extra pod BEC, no Remote ID module, no FPV camera or VTX.

| Item | Estimate (g) |
| :--- | ---: |
| 3" frame | 30 |
| SpeedyBee F405 Mini stack (keeps the INAV target) | 13 |
| 4 × 1404 motors | 38 |
| 3" props | 6 |
| M10 GPS + compass | 8 |
| ELRS nano receiver | 1 |
| XT30, capacitor, wiring, screws | 10 |
| Printed GPS mast, 35 mm legs, dovetail rail | 13 |
| **Drone, dry** | **119** |
| 4S 650 mAh LiPo/LiHV | 74 |
| Pod P cradle + straps | 10 |
| Payload (cigarette-pack size) | 25 |
| **Takeoff weight** | **~228** |

That leaves about **20 g** of margin, which is thin. Rules for the build: weigh every part as it arrives, print legs/mast/pod in lightweight PETG at low infill, and **weigh the fully loaded drone on a 0.1 g scale before every new configuration**. If it comes in heavy, the first cut is a lighter 3S 650 mAh pack (~55 g), at the cost of some thrust.

Lighter also helps flying: ~228 g against ~840–1,000 g of thrust at Alamosa altitude is about **3.7–4.4 : 1**. A 650 mAh pack gives shorter flights than 1,100 mAh; measure hover time on the first flights before planning a route length.

Pods A and B (servo, winch, magnet) will not fit under 250 g with a payload. They stay in the repo as a later, separate heavier configuration.

## 1a. Pod P — passive carry pod (first module)

- **What it is:** a male dovetail plate with a payload cradle (for example, a printed half-tube saddle with two velcro or silicone straps, or a snap-in clip). The payload goes on and comes off by hand, **disarmed, battery unplugged**.
- **Electronics:** none. The 4-pin belly connector stays unplugged and unused.
- **Payload (ian, Dec 12):** cigarette-pack size and weight, about 88 × 55 × 22 mm and ~20–30 g. This is well under the 100 g design load, so expect noticeably better thrust margin and flight time than §2.4.
- **Cradle:** open-top PETG tray sized ~90 × 57 × 24 mm inside, with the long side fore-aft, plus two straps.
- **Weight:** aim for 8–12 g (PETG), well under Pod A's 18 g.
- **Retention:** two independent holds (dovetail stop + strap, or strap + clip) so one failure can't drop the payload. Add a preflight tug test.
- **Balance:** the payload's centre must sit under the centre of gravity; trim with battery position as in the guide.
- **Firmware:** nothing pod-specific. The INAV mixer and RTH files still apply for later pods.

## 1b. Autonomous route (first mission goal)

Goal: fly a set route on its own. Two ways to set it up in INAV, with no extra hardware:
1. **Draw it on a map:** plan waypoints in INAV Configurator's Mission Control tab (or the mwp planner), upload them, then fly them with the WP mode switch.
2. **Show it by flying:** the **WP PLANNER** mode lets you fly the route by hand and save each point as you go, then replay it in WP mode.

End the mission with RTH and land. Keep the drone within visual line of sight with your hand on the radio to take over. Flying out of sight needs the §107.31 waiver (step 4).

## 2. Problems found and fixed

### 2.1 The flight controller has no S5/S6 pads (fixed in docs, needs a bench test)
The SpeedyBee F405 Mini has four motor outputs plus an LED pad and a camera-control pad. The guide wired the pods to "S5" and "S6", which do not exist. In INAV's board definition, the **CAM_CTRL ("CC") pad** is a general timer output and the **LED pad** can be switched to servo use with `timer_output_mode`.

- Pin 3 (PWM_CH1) → CC pad (Servo 1)
- Pin 4 (PWM_CH2) → LED pad (Servo 2)

**Bench test before building Pod A or B:** confirm both pads move a servo with props off. **Fallback if the LED pad will not work:** swap the EP2 receiver for a RadioMaster ER4 ELRS PWM receiver ($14.99, 3 g). It sends CRSF to the flight controller and gives spare PWM pins, so AUX3 can drive the magnet switch directly. The cost goes up by about $1.50, but the magnet can then only be switched from the radio, not from a mission.

ArduPilot on this board exposes only five outputs (M1 to M4, plus M5 on the LED pad), so `SERVO6` does not exist there. Pod B on ArduPilot needs the ER4 fallback.

### 2.2 Servo mixer read the wrong inputs (fixed)
`smix 0 0 5 …` and `smix 1 1 6 …` used INAV inputs 5 and 6, which are **RC pitch and RC yaw**, not AUX2 and AUX3. Flying with that file would have dropped the payload whenever you pushed the pitch stick forward. The corrected inputs are **9 (AUX2, channel 6)** and **10 (AUX3, channel 7)**.

### 2.3 Low-battery RTH would not have loaded (fixed)
- INAV has no `gf` command, and its `gvar` syntax is different, so those lines would have errored.
- `logic 0 1 -1 10 2 355 …` used operation 10 (NAND) on flight parameter 355, which does not exist. It never measured cell voltage.
- Rewritten as: cell voltage (flight parameter 5) < 3.55 V → held for 3 s (Delay) → latched (Sticky) → override CH8 to 2000 µs, with **NAV RTH assigned to CH8 in the Modes tab**.
- Added `failsafe_min_distance = 5000` with `failsafe_min_distance_procedure = LAND`. The guide described "land if signal is lost within 50 m", but the CLI never set it, and INAV's default procedure for that case is DROP (motors off).
- Added `nav_rth_alt_mode = AT_LEAST`, which the guide described but did not set. Removed `nav_fw_land_approach_length`, a fixed-wing-only setting.

### 2.4 Weight and thrust at Alamosa altitude (informational)
- The 135 g dry weight leaves out the 75 mm legs, GPS mast, dovetail rail, capacitor, extra BEC and a Remote ID module. Expect another **25–40 g**, for a worst-case loaded weight of **about 400–410 g**.
- At ~7,540 ft, air density is roughly 80% of sea level, so the guide's 1,050–1,250 g of static thrust becomes **about 840–1,000 g**. That is a thrust-to-weight of about **2.1–2.5 : 1** loaded, which is enough to fly but less than the guide's "> 2.8 : 1".
- Expect short flights with a 100 g payload. Measure hover time on the first flights before you plan any mission distance.

### 2.5 Pickup accuracy (informational)
GPS position hold drifts by a metre or more, while the magnet funnel tolerates about ±15 mm. Plan Pod B pickups as **line-of-sight, hand-flown** operations, not autonomous ones.

### 2.6 Compass near the magnet (informational)
When reeled up, the energized magnet sits a few centimetres under the frame. Keep the GPS/compass mast at the full 45 mm and check the heading in the Setup tab with the magnet ON before the first Pod B flight.

## 3. Not in the BOM yet (goes into Step 2)

| Item | Why | Rough cost |
| :--- | :--- | :--- |
| FAA Remote ID broadcast module | Required for any drone over 250 g unless you fly only at a FAA-Recognized Identification Area (FRIA) | $30–60 (to be priced in Step 2) |
| 5 V 3 A BEC for the pod rail | §1, pod power | ~$5 |
| JST-XH 4-pin connectors, 28 AWG silicone wire, 1N4007 diodes, 470 µF 35 V capacitor, M2/M3 hardware | Already listed as "leftover budget" | ~$12 |
| Spare props | They break | ~$3 |
| Shipping from about 9 merchants | Not counted in the $187.75 | Step 2 will consolidate |

**Realistic total:** about $210–250 with shipping, or more with a Remote ID module. Step 2 will try to bring this down.

## 4. Open questions for ian
1. Do you already own the **ELRS 2.4 GHz radio, LiPo/LiHV balance charger, soldering iron and 3D printer**?
2. Will you fly **recreationally** (under the hobby rules, Remote ID or a FRIA) or under **Part 107**? This decides whether you need the Remote Pilot Certificate now, or only later for the BVLOS waiver.
3. Is it OK to budget for the separate pod BEC and a Remote ID module, even though they push the total past $200?

## Sources
- INAV servo mixer input IDs: [docs/Mixer.md](https://github.com/iNavFlight/inav/blob/master/docs/Mixer.md)
- INAV logic conditions and flight parameters: [docs/Programming Framework.md](https://github.com/iNavFlight/inav/blob/master/docs/Programming%20Framework.md)
- INAV settings reference: [docs/Settings.md](https://github.com/iNavFlight/inav/blob/master/docs/Settings.md)
- INAV board definition: [target/SPEEDYBEEF405MINI](https://github.com/iNavFlight/inav/tree/master/src/main/target/SPEEDYBEEF405MINI)
- ArduPilot board page (5 PWM outputs, 5 V 2 A BEC): [ardupilot.org](https://ardupilot.org/copter/docs/common-speedybeef405-mini.html)
- Battery weight: [Rotor Village](https://rotorvillage.ca/gnb-long-range-1100mah-4s-60c-lipo-xt30-hv-4-35)
- ER4 receiver: [RadioMaster](https://www.radiomasterrc.com/products/er4-2-4ghz-elrs-pwm-receiver)
