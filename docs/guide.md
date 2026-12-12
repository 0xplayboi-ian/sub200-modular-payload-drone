# Sub-$200 Modular Autonomous Payload Drone: Complete Engineering, Wiring, Firmware & FAA BVLOS Guide

> **Document Purpose & AI-Friendly Structure:** This specification document provides a complete, deterministic engineering blueprint for building a sub-$200, 3-inch autonomous quadcopter capable of carrying 50–100 g document payloads using two hot-swappable belly pods (Module A: Outgoing Drop Pod; Module B: Incoming Winch + Electromagnet Pickup Pod). It includes verified, in-stock component links and alternatives, a 4-pin quick-swap wiring pinout, unified INAV 7.x/8.x and ArduPilot switch configurations (requiring zero firmware reflashing between pod swaps), battery failsafe and Return-to-Home (RTH) parameters, high-altitude tuning adjustments (specifically calibrated for ~7,500 ft elevation such as Alamosa, CO), and the regulatory workflow for obtaining an FAA Part 107 § 107.31 BVLOS waiver.

---

> **Corrections (Dec 2026):** the firmware files in `firmware/` and [`final-config.md`](final-config.md) supersede the CLI blocks and S5/S6 pad references in §4–§6 of this guide. The original smix inputs fired the pods from the pitch/yaw sticks, and the original low-battery logic would not load in INAV.

## 1. System Architecture Overview

* **Airframe Class:** 3-inch True-X carbon fiber micro-quadcopter (142 mm wheelbase).
* **Dry Weight (Airframe + Avionics, No Battery/Pod):** ~135 g.
* **Battery Weight (4S 1100 mAh LiHV):** ~88 g.
* **Module A (Outgoing Drop Pod):** ~18 g (9g metal-gear servo + 3D-printed dovetail bracket).
* **Module B (Incoming Winch + Magnet Pod):** ~48 g (360° continuous servo + 5V 2.5 kg electromagnet + 5V PWM MOSFET switch + 3D-printed spool/housing + 1 m tether).
* **Payload Target:** 50–100 g rolled document tube with ferromagnetic steel strike washer (M20/M25 flat steel washer).
* **All-Up Weight (AUW):**
  * Outbound Mission (with 100 g payload): `135g + 88g + 18g + 100g = 341 g`
  * Inbound Empty Leg: `135g + 88g + 48g = 271 g`
  * Inbound Loaded Leg (with 100 g payload): `135g + 88g + 48g + 100g = 371 g`
* **Total Static Thrust (4x 1404 2750KV–3800KV motors on 3" tri-blade props @ 4S):** ~1,050–1,250 g (Thrust-to-Weight Ratio > 2.8:1 at max AUW).
* **Assumptions:** Sub-$200 budget covers the complete flight-ready drone, battery, and both modular payload pods. It assumes you already own an ExpressLRS (ELRS) 2.4 GHz radio transmitter, a LiPo/LiHV balance charger, a soldering iron, and access to a 3D printer (PLA+/PETG/TPU).

---

## 2. Sub-$200 Bill of Materials (BOM) — Verified In-Stock Links & Alternatives

All primary links below were verified as **in stock for immediate online purchase** as of November 28, 2026.

| Subsystem | Primary Component (Verified In Stock) | Primary Price | Verified Merchant & Link | In-Stock Alternative | Alt Price | Alt Merchant & Link |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Frame** | DarwinFPV Baby Ape 3" Quadcopter Frame Kit (142mm, 1.5mm carbon) | $19.99 | [DarwinFPV](https://darwinfpv.com/products/darwin-baby-ape-3-quadcopter-frame?variant=40864931348655) | DarwinFPV BabyApe III 3" Freestyle Frame | $24.99 | [DarwinFPV](https://darwinfpv.com/products/babyape-%E2%85%B2-3-inch-freestyle-fpv-drone-frame) |
| **FC + ESC Stack** | SpeedyBee F405 Mini BLS 35A V2 20x20 Stack (Barometer, 4 UARTs, Servo pads) | $56.87 | [eBay - lhii5422](https://www.ebay.com/itm/800896006044?var=657700634390) | SpeedyBee F405 Mini 35A Stack | $95.00 | [Next FPV](https://www.nextfpv.com/products/speedybee-f405-mini-35a-stack) |
| **Motors (x4)** | Happymodel EX1404 2750KV 3–4S Brushless Motor (1.5mm shaft) — Qty 4 ($9.99 ea) | $39.96 | [SpeedyFPV](https://speedyfpv.com/products/happymodel-ex1404-3-4s-brushless-motor-1-5mm-shaft-2750kv-3500-4800kv-red-black-wire?variant=43861293269206) | T-HOBBY F1404 2900KV Brushless Motor — Qty 4 ($13.52 ea) | $54.08 | [T-Hobby](https://www.t-hobby.com/products/micro-fpv-drones-brushless-motor) |
| **Propellers** | Gemfan 3016 Hurricane Durable 3-Blade 1.5mm Shaft (Set of 4) | $3.11 | [NewBeeDrone](https://newbeedrone.com/products/gemfan-3016-hurricane-durable-3-blade?variant=32242296225875) | HQProp DT76MMX3 V2 3" 3-Blade 1.5mm Shaft (Set of 4) | $2.79 | [Tiny Whoop](https://www.tinywhoop.com/products/hqprop-dt76mmx3-v2-3-3-blade-1-5mm-shaft) |
| **GPS + Compass** | NEO-M10 GPS Module with QMC5883 Compass | $16.99 | [SpeedyFPV](https://speedyfpv.com/products/m10-gps-module-new-product?variant=47029102117078) | Foxeer M10Q-180 Mini GPS w/ QMC5883 Compass | $27.99 | [SpeedyFPV](https://speedyfpv.com/products/foxeer-m10q-120-mini-gps-with-compass?variant=45572172447958) |
| **RC Receiver** | Happymodel 2.4GHz ExpressLRS EP2 Nano RX (Ceramic Antenna) | $13.49 | [Five33](https://flyfive33.com/collections/discountable/products/happymodel-2-4g-expresslrs-ep2-rx-receiver-module) | HappyModel ExpressLRS EP2 2.4GHz RX | $14.73 | [Rotor Village](https://rotorvillage.ca/happymodel-expresslrs-ep2-2-4ghz-rx/) |
| **Flight Battery** | GNB Long Range 1100mAh 4S 60C LiHV XT30 (88g) | $17.58 | [Rotor Village](https://morevolts.ca/gnb-long-range-1100mah-4s-60c-lipo-xt30-hv-4-35/) | Pyrodrone Graphene 1100mAh 4S 75C LiPo XT30 (113g) | $23.99 | [Pyrodrone](https://pyrodrone.com/products/pyrodrone-graphene-1100mah-4s-14-8v-75c-xt30?variant=32936552824875) |
| **Pod A Servo** | MG90S Metal Gear Micro Servo (180° Drop Pin Actuator) | $2.59 | [Waveshare](https://www.waveshare.com/mg90s-servo.htm) | TowerPro MG90S Metal Gear Micro Servo | $10.99 | [Banggood](https://www.banggood.com/MG90S-Metal-Gear-RC-Micro-Analog-Servo-13_4g-for-ZOHD-Volantex-Airplane-RC-Helicopter-Car-Boat-Model-p-1976433.html) |
| **Pod B Winch Servo** | FEETECH FS90R 9g 360° Continuous Rotation Micro Servo | $5.80 | [RobotShop](https://www.robotshop.com/products/9g-continuous-rotation-micro-servo) | Barnabas 9g Continuous Rotation Servo (360°) | $6.95 | [Barnabas Robotics](https://shop.barnabasrobotics.com/products/9g-continous-servo-motor-360-degrees?variant=32452112056413) |
| **Pod B Electromagnet** | Adafruit 5V Electromagnet - 2.5 Kg Holding Force (Product 3872, 220mA) | $6.38 | [Adafruit Industries](https://www.adafruit.com/product/3872) | Adafruit 5V 2.5 Kg Electromagnet (P20/15) | $7.50 | [Electromaker](https://www.electromaker.io/shop/product/5v-electromagnet-25-kg-holding-force-p2015) |
| **Pod B PWM Switch** | RC Drone PWM On/Off Relay Switch Module (5V) | $4.99 | [eBay - satisfyelectronics](https://www.ebay.com/itm/175373228800) | Novixy RC Relay Switch 5V-12V PWM Module | $8.55 | [Walmart](https://www.walmart.com/ip/Novixy-RC-Relay-Switch-5V-12V-PWM-Light-Controller-Module-for-Model-Aircraft-20A-Single-Channel-Remote-Control-Switch-for-LED-Lights-Cameras/21194201017) |

### Total Cost Rollup (Primary Build)
* **Base Drone Airframe & Avionics:** `$19.99 + $56.87 + $39.96 + $3.11 + $16.99 + $13.49 + $17.58 = $167.99`
* **Module A (Outgoing Drop Pod):** `$2.59`
* **Module B (Incoming Winch + Electromagnet Pod):** `$5.80 + $6.38 + $4.99 = $17.17`
* **Grand Total (Drone + Battery + Both Pods):** **`$187.75`** *(Leaves ~$12.25 for 4-pin JST-XH connectors, 28 AWG silicone wire, 1N4007 flyback diode, and M2/M3 hardware).*

---

## 3. Hardware & Mechanical Assembly Instructions

### 3.1 Frame & Stack Mounting (20x20 mm Conversion)
1. **Adapter Plate:** The DarwinFPV Baby Ape 3" frame features a `25.5 x 25.5 mm` whoop AIO mounting pattern and a rear `20 x 20 mm` VTX mount. Either mount the SpeedyBee F405 Mini stack (`20 x 20 mm`) on the rear `20 x 20 mm` holes (extending motor wires slightly) or print a 2 mm thick `25.5 mm to 20 mm` carbon/PETG center adapter plate so the Flight Controller sits dead-center on the Center of Gravity (CoG).
2. **ESC & Motor Soldering:**
   * Solder the 4x Happymodel EX1404 motors to the SpeedyBee BLS 35A Mini V2 4-in-1 ESC pads. Motor spin direction does not matter during soldering—reverse any reversed motors digitally via BLHeliSuite / ESC Configurator later.
   * Solder the XT30 battery pigtail (with a low-ESR 35V 470µF capacitor across `+` and `-`) to the ESC battery pads.
3. **GPS & Compass Mounting (Critical for Autonomy):**
   * Mount the NEO-M10 + QMC5883 module on a **3D-printed rear mast at least 35–45 mm above the top plate** and away from battery power leads.
   * Point the GPS arrow forward toward the nose of the drone. Keep the compass away from the electromagnet in Module B to prevent magnetic heading distortion when the magnet energizes.
4. **ExpressLRS Receiver Wiring:**
   * Wire the Happymodel EP2 RX to **UART 2** on the SpeedyBee F405 Mini (`5V -> 5V`, `GND -> GND`, `TX -> R2`, `RX -> T2`).
   * Keep **UART 4** untouched so the onboard Bluetooth chip continues working with the SpeedyBee mobile app.
5. **GPS Wiring:**
   * Wire the NEO-M10 + QMC5883 to **UART 1 + I2C**:
     * `VCC -> 5V` (or `4V5` pad so GPS gets power over USB during bench setup)
     * `GND -> GND`
     * `TX -> R1`
     * `RX -> T1`
     * `SDA -> SDA`
     * `SCL -> SCL`

### 3.2 Tall Landing Gear & Universal Quick-Swap Belly Rail
1. **Landing Skids:** Print four snap-on or M2-bolted PETG/TPU landing legs that give **75 mm of ground clearance** underneath the bottom carbon plate. This ensures neither Module A nor Module B strikes the ground on takeoff/landing.
2. **Dovetail Receiver Plate:** Bolt a 3D-printed female dovetail slide rail (`40 mm x 35 mm x 6 mm`) to the underside of the bottom plate directly beneath the drone's Center of Gravity. Include a rear spring-loaded latch tab or M3 knurled thumbscrew stop so pods cannot slide out under flight vibration.

### 3.3 Payload Pod Mechanical Construction
* **Module A (Outgoing Drop Pod — ~18 g):**
  * Print a male dovetail plate with a side cradle for the **MG90S metal-gear servo** and two rigid fork arms spaced 15 mm apart.
  * Drill a 2 mm hole through both fork arms. The servo horn pushes a 1.5 mm steel music-wire pin through both fork arms and through a loop/ring on your rolled document tube.
  * When triggered, the servo retracts the pin 45°, dropping the document tube cleanly.
* **Module B (Incoming Winch + Electromagnet Pod — ~48 g):**
  * Print a compact open-frame spool housing on a male dovetail plate. Mount the **FEETECH FS90R 360° continuous servo** on one wall and press-fit a 25 mm diameter spool onto its round servo horn.
  * Mount the **5V PWM Relay/MOSFET switch** inside the pod shell.
  * Wind **1.0 meter of braided Kevlar line** paired with **two-conductor 28 AWG ultra-flexible silicone wire** onto the spool. Do not exceed 1.5 m; longer lines create pendulum oscillations that destabilize the PID loop.
  * Terminate the tether at the **Adafruit 5V 2.5 kg Electromagnet** (22.7 g, 20 mm diameter).
  * **Mandatory Flyback Diode:** Solder a **1N4007 diode** directly across the electromagnet's two power leads (silver cathode stripe toward `+5V`, anode toward `GND`) to absorb inductive voltage spikes when power cuts off.
  * **Self-Centering Alignment Funnel:** 3D-print a 40 mm wide conical shroud around the face of the electromagnet. When lowered onto a document tube capped with a 25 mm flat steel washer, the funnel guides the washer flush onto the magnet face even with ±15 mm of hover drift.

---

## 4. Universal 4-Pin Quick-Swap Wiring Architecture

### 4.1 Drone-Side 4-Pin Belly Connector (Female JST-XH 2.54mm or Servo Header)
Mount a **4-pin female locking connector** (JST-XH 4-pin or keyed 4-pin DuPont) at the front edge of the belly dovetail rail, wired directly to the SpeedyBee F405 Mini flight controller:

| Pin # | Wire Color | Signal Name | Flight Controller Pad | Electrical Specification & Role |
| :--- | :--- | :--- | :--- | :--- |
| **Pin 1** | Red | `+5V_BEC` | `5V` (2A BEC rail) | Shared 5V power rail (Powers MG90S in Pod A; powers FS90R + 220mA Magnet in Pod B). |
| **Pin 2** | Black | `GND` | `GND` | Common ground reference for power and PWM signals. |
| **Pin 3** | Yellow | `PWM_CH1` | `S5` (or `M5` remapped) | **Primary Actuator Channel** (Controls Drop Servo in Pod A; controls Winch Servo in Pod B). |
| **Pin 4** | White/Blue | `PWM_CH2` | `S6` (or `M6` remapped) | **Secondary Actuator Channel** (Unused/NC in Pod A; controls Electromagnet Switch in Pod B). |

> **Current Budget Check:** SpeedyBee F405 Mini provides a `5V 2A` BEC. In Pod B, peak combined draw is `~600 mA` (FS90R winch under load) + `220 mA` (Adafruit 5V electromagnet) + `~150 mA` (GPS + ELRS RX) = **`970 mA` total**, leaving >50% headroom without browning out the F405 processor.

### 4.2 Pod-Side Wiring Pinouts (Zero Reconfiguration Needed)

#### Module A Plug (Outgoing Drop Pod)
* **Pin 1 (`+5V_BEC`)** → MG90S Red (`+5V`)
* **Pin 2 (`GND`)** → MG90S Brown (`GND`)
* **Pin 3 (`PWM_CH1`)** → MG90S Orange (`Signal`)
* **Pin 4 (`PWM_CH2`)** → *Not Connected (Empty pin cavity)*

#### Module B Plug (Incoming Winch + Magnet Pod)
* **Pin 1 (`+5V_BEC`)** → Y-split to FS90R Red (`+5V`) **AND** PWM Switch `VIN+`
* **Pin 2 (`GND`)** → Y-split to FS90R Brown (`GND`) **AND** PWM Switch `GND`
* **Pin 3 (`PWM_CH1`)** → FS90R Orange (`Signal`)
* **Pin 4 (`PWM_CH2`)** → PWM Switch `Signal`
* **PWM Switch Output (`OUT+` / `OUT-`)** → Tether 28 AWG wires → Electromagnet + `1N4007` Flyback Diode

---

## 5. Unified Firmware Setup (Zero Changes Between Pod Swaps)

By mapping a **3-position switch (`AUX 2`)** to `PWM_CH1` and a **2-position switch (`AUX 3`)** to `PWM_CH2`, both pods operate natively with the exact same firmware profile:

| Transmitter Switch | PWM Value | Module A Behavior (Drop Pod) | Module B Behavior (Winch + Magnet Pod) |
| :--- | :--- | :--- | :--- |
| **AUX 2 — Pos Low** | `1000 µs` | **Lock Pin Closed** (Hold payload) | **Winch Reel UP** (Retract tether) |
| **AUX 2 — Pos Mid** | `1500 µs` | **Lock Pin Closed** (Safe neutral) | **Winch STOP** (Hold tether height) |
| **AUX 2 — Pos High** | `2000 µs` | **Retract Pin** (Drop payload) | **Winch Reel DOWN** (Lower tether) |
| **AUX 3 — Pos Low** | `1000 µs` | *Ignored (Pin 4 NC)* | **Electromagnet OFF** (Drop/Release) |
| **AUX 3 — Pos High** | `2000 µs` | *Ignored (Pin 4 NC)* | **Electromagnet ON** (Grab/Hold load) |

> **Calibration Note for FS90R Winch:** Use the small recessed potentiometer on the back of the FEETECH FS90R servo with a micro screwdriver while `AUX 2` is centered at `1500 µs` until the spool comes to a complete dead stop.

### 5.1 INAV 7.x / 8.x Configuration & CLI Setup
1. **Flash Target:** Flash INAV firmware for target `SPEEDYBEEF405MINI` (or `SPEEDYBEEF405V4` if using the 30x30 version).
2. **Ports Tab:**
   * `UART 1`: Enable **GPS** (Baud `115200`).
   * `UART 2`: Enable **Serial RX** (CRSF protocol for ExpressLRS).
   * `UART 4`: Keep **MSP** enabled (`115200`) for Bluetooth app access.
3. **Configuration Tab:**
   * Magnetometer: Set to `QMC5883` and align orientation (`CW 180° Flip` if mounted inverted; verify North matches physical heading in Setup tab).
   * Barometer: `BMP280` / `SPL06` (auto-detected).
   * Enable **Continuous Servo Trim** and **PWM Servo Outputs**.
4. **Mixer & Outputs Tab (CLI Commands):**
   Paste the following into the INAV CLI tab and type `save`:

```text
# Map AUX2 (Channel 6) and AUX3 (Channel 7) to Servo Outputs 1 and 2
smix reset
smix 0 0 5 100 0 -1
smix 1 1 6 100 0 -1

# Configure Servo Endpoints (1000us to 2000us, neutral 1500us)
servo 0 1000 2000 1500 100
servo 1 1000 2000 1500 100

# Verify output mapping in Outputs tab so Servo 1 = S5 and Servo 2 = S6
save
```

### 5.2 ArduPilot (ArduCopter 4.5+) Alternative Setup
If you prefer ArduCopter for complex MAVLink missions or companion-computer scripting:
1. Flash `SpeedyBeeF405Mini` ArduCopter firmware.
2. Set the following parameters in Mission Planner / QGroundControl:
   * `SERVO5_FUNCTION = 56` *(RCIN6 Pass-Through → AUX 2 controls Pod A Drop / Pod B Winch)*
   * `SERVO6_FUNCTION = 57` *(RCIN7 Pass-Through → AUX 3 controls Pod B Electromagnet)*
   * `SERVO5_MIN = 1000`, `SERVO5_TRIM = 1500`, `SERVO5_MAX = 2000`
   * `SERVO6_MIN = 1000`, `SERVO6_TRIM = 1000`, `SERVO6_MAX = 2000`
   * *Autonomous Waypoint Drop:* In an ArduPilot mission plan, insert a `DO_SET_SERVO` command (`Servo No: 5`, `PWM: 2000` for Pod A drop; or `Servo No: 6`, `PWM: 1000` for Pod B magnet release) directly after the target `WAYPOINT` command.

---

## 6. INAV Battery Failsafe & Automated Return-to-Home (RTH) Configuration

To prevent the drone from running out of power mid-mission—especially when carrying a 100 g payload against headwinds or at high altitude—configure **both** voltage-based RTH triggers and signal-loss failsafes in INAV.

### 6.1 4S LiPo / LiHV Voltage Thresholds (Under Load)
* **Full Charge:** `16.8V` (4.20V/cell standard LiPo) or `17.4V` (4.35V/cell LiHV).
* **Warning / Turn-Back Trigger (`3.55V/cell` under load):** `14.2V` *(Triggers automated RTH while ~25–30% reserve remains to fly home and land).*
* **Critical / Forced Land (`3.35V/cell` under load):** `13.4V` *(Forces immediate controlled descent if battery sags critically).*

### 6.2 Step-by-Step INAV Battery & Failsafe Setup
1. **Battery Tab (INAV Configurator):**
   * **Cell Count:** `4` (or `0` for auto-detect, though hardcoding `4` prevents misreads on a partially discharged pack).
   * **Minimum Cell Voltage:** `3.30 V`
   * **Warning Cell Voltage:** `3.55 V` *(Sets OSD low-battery alert and RTH trigger baseline).*
   * **Maximum Cell Voltage:** `4.35 V` *(Use `4.20 V` if using standard 4S LiPo instead of LiHV).*
   * **Battery Capacity:** `1100 mAh` (Set `Capacity Warning` to `300 mAh` remaining; `Capacity Critical` to `150 mAh` remaining).
2. **Failsafe Tab:**
   * **Failsafe Procedure:** Select **`RTH` (Return to Home)**.
   * **Minimum Distance for RTH:** `50 m` *(If RC signal drops within 50 m of home, drone lands in place rather than climbing high).*
   * **RTH Altitude:** `30 m` (100 ft AGL) — or higher than the tallest tree/building in your operating area.
   * **RTH Climb Strategy:** `AT_LEAST` *(Climbs to 30 m if currently lower; maintains current altitude if already higher).*
   * **Landing After RTH:** `ON` *(Automatically descends and disarms once overhead Home).*
3. **Programming Auto-RTH on Low Battery (INAV Logic Conditions / CLI):**
   In INAV, standard battery warnings flash the OSD, while **Logic Conditions + Global Functions** automate an immediate RTH override when voltage or mAh drops below your safe return threshold. Paste this into the INAV CLI:

```text
# Battery Voltage & Capacity Thresholds (4S Pack)
set bat_cells = 4
set vbat_min_cell_voltage = 330
set vbat_warning_cell_voltage = 355
set vbat_max_cell_voltage = 435
set battery_capacity = 1100
set battery_capacity_warning = 300
set battery_capacity_critical = 150

# RTH & Failsafe Behavior
set failsafe_procedure = RTH
set nav_rth_altitude = 3000
set nav_rth_climb_first = ON
set nav_rth_allow_landing = ALWAYS
set nav_rth_home_altitude = 0
set nav_fw_land_approach_length = 0

# Logic Condition 0: Trigger if Cell Voltage < 3.55V for > 3 seconds (avoids brief throttle punch false triggers)
logic 0 1 -1 10 2 355 0 0 3000

# Global Function 0: When Logic Condition 0 is TRUE, override flight mode to NAV RTH
gvar 0 0 0 0
gf 0 1 0 12 0 0 0

save
```

> **High-Altitude Calibration Note (e.g., ~7,500 ft in Alamosa, CO):** At 7,500 ft elevation, air density is roughly **20–25% lower** than at sea level. Your motors will spin at higher RPM (~12–15% higher hover throttle) and draw more current. Raise `vbat_warning_cell_voltage` from `355` (3.55V) to **`362` (3.62V)** and set `nav_mc_hover_thr` around `1550–1600` after a test hover so the drone reserves extra energy for the return trip and landing flare.

---

## 7. Pre-Flight & Mission Execution Checklist

1. **Bench Check (Props Off):**
   * Verify GPS locks **10+ satellites** and compass heading matches magnetic north.
   * Slide on **Module A**, plug in the 4-pin connector, and toggle `AUX 2` to confirm the drop pin locks (`1000/1500 µs`) and retracts (`2000 µs`).
   * Swap to **Module B**, toggle `AUX 2` to confirm winch `Up / Stop / Down`, and toggle `AUX 3` to verify the electromagnet grabs a steel washer firmly and releases cleanly with zero residual stickiness.
2. **Pre-Flight Weight & Balance:**
   * Attach the rolled 50–100 g document tube and check that the drone balances level when lifted by the center top plate. Slide the LiHV battery forward or backward slightly to trim CoG.
3. **Outbound Mission (Module A):**
   * Arm in `ANGLE` or `NAV POSHOLD` mode, climb to cruise altitude (20–40 m AGL), engage waypoint mission or fly to drop zone, toggle `AUX 2` High to release outgoing documents, and trigger `NAV RTH` to return to base.
4. **Turnaround & Inbound Pickup Mission (Module B):**
   * Disarm, unplug battery, unclip Module A, slide on Module B, plug in 4-pin connector and a fresh 4S LiHV pack.
   * Fly to pickup target, enter `NAV POSHOLD` at ~1.2 m AGL, energize electromagnet (`AUX 3 High`), lower winch (`AUX 2 High`) until the alignment funnel seats onto the incoming document tube's steel washer, reel up (`AUX 2 Low`), center winch switch (`AUX 2 Mid`), and fly back to base.

---

## 8. How to Obtain an FAA Part 107 BVLOS Waiver (§ 107.31)

Under current U.S. federal regulations (**14 CFR § 107.31**), flying any drone Beyond Visual Line of Sight (BVLOS) without a Visual Observer (VO) maintaining unaided sight of the aircraft is prohibited unless you hold an approved **FAA Part 107 Operational Waiver** (note: the proposed **FAA Part 108** routine BVLOS rule remains in final federal rulemaking review as of late November 2026 and is not yet in effect).

### Step-by-Step FAA § 107.31 Waiver Application Process

1. **Prerequisites (Before Applying):**
   * **Remote Pilot Certificate:** Hold an active **FAA Part 107 Remote Pilot Certificate** (pass the Aeronautical Knowledge Test at an FAA-approved testing center).
   * **Drone Registration & Remote ID:** Register the DIY drone on **FAADroneZone** ($5 fee; required for any drone over 0.55 lbs / 250 g, which this 271–371 g build exceeds). Attach an **FAA-compliant Standard or Broadcast Remote ID module** (e.g., Holybro/Drotek/BlueMark Remote ID module, ~10 g, ~$40–$60) and list its serial number on your registration.
   * **Airspace Check:** Determine whether your route is in Class G (uncontrolled) airspace or controlled airspace (Class B, C, D, or E surface). Controlled airspace requires a separate LAANC or FAADroneZone Airspace Authorization.

2. **Portal Submission (Aviation Integrated Safety Services):**
   * Log in to the FAA's **Aviation Integrated Safety (AIS) Services** portal via [FAA Part 107 Waivers](https://www.faa.gov/uas/commercial_operators/part_107_waivers) (formerly submitted directly in FAADroneZone).
   * Select **Operational Waiver** and specify **14 CFR § 107.31 (Visual Line of Sight Aircraft Operation)**—and **§ 107.33** if using Visual Observers in a daisy-chain configuration.

3. **Drafting the Waiver Safety Explanation (WSEG) — What the FAA Requires:**
   The FAA evaluates § 107.31 waivers strictly on **air risk** (avoiding manned aircraft) and **ground risk** (protecting people/property on the ground). Your application must address every item in the FAA's § 107.31 Waiver Safety Explanation Guidelines:
   * **Concept of Operations (ConOps):** Define exact geographic boundaries (upload a KML/KMZ polygon or map coordinates), maximum altitude (typically **200 ft AGL or lower** for non-DAA shielded/low-altitude waivers), time of day (daylight only unless also waiving § 107.29 with a 3-statute-mile anti-collision strobe), and population density (sparsely populated / rural areas approve significantly faster than urban areas).
   * **Detect-and-Avoid (DAA) / Airspace Deconfliction Strategy:** Explain how you will see and yield to manned aircraft without direct eyesight:
     * *Option A (Shielded / Low-Altitude Operations):* Restrict flights to within 50–100 ft of existing obstacles/terrain or below 200 ft AGL in low-traffic Class G airspace, paired with a ground-based **ADS-B In receiver** (such as a PingUSB or uAvionix receiver) and visual/auditory observers.
     * *Option B (Daisy-Chain Visual Observers):* Station one or more VOs along the route with instant two-way radio communication to the Remote Pilot in Command (RPIC).
   * **Command & Control (C2) Link Reliability & Lost-Link Failsafe:**
     * Document your **ExpressLRS 2.4 GHz** link budget, telemetry feedback (RSSI/LQ alerts on transmitter), and exact lost-link behavior: if C2 link drops for > 1.5 seconds, INAV automatically triggers **RTH at 30 m AGL** and lands at Home.
   * **Navigation & Geofencing:**
     * Detail the **NEO-M10 multi-constellation GNSS + QMC5883 compass** redundancy, pre-flight satellite minimum (e.g., minimum 10 satellites, HDOP < 1.5 before arming), and hard geofence boundaries programmed in INAV/ArduPilot.
   * **Payload Drop & Pickup Safety (§ 107.23 / § 107.31):**
     * Explicitly state that the 50–100 g payload consists solely of non-hazardous paper documents in a soft/lightweight container, dropped only inside an access-controlled target zone clear of non-participants, and that the module uses a fail-safe latch/magnet with positive switch confirmation.
   * **Anti-Collision Lighting:**
     * Install a high-intensity **anti-collision strobe visible for at least 3 statute miles** to aid manned pilots in spotting the aircraft.

4. **Review Timeline & Follow-Up:**
   * The FAA aims to review waiver applications within **90 days**.
   * Monitor your AIS portal and email closely: if the FAA issues a **Request for Information (RFI)** asking for technical clarifications, you must respond within **30 days** or the application is automatically canceled.
   * Approved waivers are typically valid for **4 years** and specify exact operating limitations (e.g., max 200 ft AGL, sparse population, ADS-B In required, preplanned geofenced routes).
