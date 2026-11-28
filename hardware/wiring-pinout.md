# Universal 4-Pin Quick-Swap Wiring Pinout

One keyed 4-pin connector on the belly dovetail rail serves **both** pods. Swapping pods never requires firmware changes.

## Drone-Side Connector (female JST-XH 4-pin, front edge of belly rail)

| Pin | Wire Color | Signal | FC Pad (SpeedyBee F405 Mini) | Role |
| :-- | :--- | :--- | :--- | :--- |
| 1 | Red | `+5V_BEC` | `5V` (2A BEC rail) | Shared 5V rail for both pods |
| 2 | Black | `GND` | `GND` | Common ground |
| 3 | Yellow | `PWM_CH1` | `S5` (or remapped `M5`) | Primary actuator: Pod A drop servo / Pod B winch servo |
| 4 | White/Blue | `PWM_CH2` | `S6` (or remapped `M6`) | Secondary actuator: NC in Pod A / electromagnet switch in Pod B |

**Current budget (Pod B worst case):** 600 mA (FS90R winch under load) + 220 mA (electromagnet) + 150 mA (GPS + ELRS RX) ≈ **970 mA** on a 2A BEC → >50% headroom.

## Module A Plug (Outgoing Drop Pod)

| Pin | Goes to |
| :-- | :--- |
| 1 `+5V_BEC` | MG90S Red (+5V) |
| 2 `GND` | MG90S Brown (GND) |
| 3 `PWM_CH1` | MG90S Orange (Signal) |
| 4 `PWM_CH2` | *Not connected* (empty pin cavity) |

## Module B Plug (Incoming Winch + Magnet Pod)

| Pin | Goes to |
| :-- | :--- |
| 1 `+5V_BEC` | Y-split → FS90R Red **and** PWM switch `VIN+` |
| 2 `GND` | Y-split → FS90R Brown **and** PWM switch `GND` |
| 3 `PWM_CH1` | FS90R Orange (Signal) |
| 4 `PWM_CH2` | PWM switch `Signal` |

PWM switch `OUT+`/`OUT-` → 28 AWG tether wires → electromagnet with **1N4007 flyback diode across the magnet leads** (cathode stripe toward +5V, anode toward GND). **Mandatory.**

## Other Wiring (fixed, not pod-dependent)

| Device | Connection |
| :--- | :--- |
| ExpressLRS EP2 RX | UART 2: `5V→5V`, `GND→GND`, `TX→R2`, `RX→T2` (leave UART 4 for Bluetooth app) |
| NEO-M10 GPS + QMC5883 | UART 1 + I2C: `VCC→4V5/5V`, `GND→GND`, `TX→R1`, `RX→T1`, `SDA→SDA`, `SCL→SCL` |
| Battery pigtail | XT30 on ESC battery pads, with low-ESR 35V 470 µF capacitor across + / − |

## Switch Map (identical firmware for both pods)

| TX Switch | PWM | Pod A (Drop) | Pod B (Winch + Magnet) |
| :--- | :--- | :--- | :--- |
| AUX2 Low | 1000 µs | Pin locked (hold) | Winch reel UP |
| AUX2 Mid | 1500 µs | Pin locked (neutral) | Winch STOP |
| AUX2 High | 2000 µs | Pin retracted (drop) | Winch reel DOWN |
| AUX3 Low | 1000 µs | Ignored (NC) | Electromagnet OFF |
| AUX3 High | 2000 µs | Ignored (NC) | Electromagnet ON |

> FS90R calibration: with AUX2 centered at 1500 µs, turn the recessed potentiometer on the back of the servo until the spool dead-stops.
