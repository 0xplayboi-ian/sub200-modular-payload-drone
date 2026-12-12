# Sub-$200 Modular Autonomous Payload Drone

A complete, open engineering blueprint for a **sub-$200, 3-inch autonomous quadcopter** that carries **50–100 g document payloads** using two **hot-swappable belly pods**:

- **Module A — Outgoing Drop Pod** (~18 g): MG90S servo actuated drop pin for releasing a rolled document tube.
- **Module B — Incoming Winch + Magnet Pod** (~48 g): FS90R 360° winch with 1 m Kevlar tether and a 5 V 2.5 kg electromagnet for autonomous pickup.

Both pods plug into a universal **4-pin quick-swap connector** and run on the **exact same firmware profile** — zero reflashing or reconfiguration between swaps.

## Highlights

| Spec | Value |
| :--- | :--- |
| Airframe | 3" True-X carbon fiber, 142 mm wheelbase (DarwinFPV Baby Ape) |
| All-Up Weight | 271–371 g depending on leg/pod/payload |
| Thrust-to-Weight | > 2.8 : 1 at max AUW |
| Autonomy | GPS (NEO-M10 + QMC5883), INAV RTH, logic-condition low-battery auto-RTH |
| Budget | **$187.75** total (drone + battery + both pods) |
| Firmware | INAV 7.x/8.x (primary) or ArduPilot 4.5+ (alternative) |
| High-altitude tune | Calibrated for ~7,500 ft elevation (e.g. Alamosa, CO) |
| Regulatory | Full FAA Part 107 § 107.31 BVLOS waiver workflow included |

## Repository Layout

```
├── docs/
│   ├── guide.md                  # Full engineering, wiring, firmware & FAA guide
│   └── final-config.md           # Locked build config + corrections (read first)
├── firmware/
│   ├── inav/
│   │   ├── mixer-servo-cli.txt   # AUX2/AUX3 → servo output mapping
│   │   └── failsafe-rth-cli.txt  # Battery thresholds, RTH, logic conditions
│   └── ardupilot/
│       └── params.parm           # SERVO5/6 pass-through parameters
├── hardware/
│   ├── bom.csv                   # Verified in-stock bill of materials
│   └── wiring-pinout.md          # 4-pin quick-swap connector pinout
└── checklists/
    ├── preflight.md              # Bench checks, weight & balance
    └── mission.md                # Outbound drop / inbound pickup procedures
```

## Quick Start

1. **Buy parts** — see [`hardware/bom.csv`](hardware/bom.csv) (verified in-stock as of Nov 2026, ~$188 total).
2. **Build** — follow [§3 of the guide](docs/guide.md#3-hardware--mechanical-assembly-instructions) for frame, stack, GPS mast, landing gear, and pod construction.
3. **Wire** — connect the 4-pin belly connector per [`hardware/wiring-pinout.md`](hardware/wiring-pinout.md).
4. **Flash & configure** — INAV target `SPEEDYBEEF405MINI`, then paste the CLI files in `firmware/inav/`.
5. **Test** — run `checklists/preflight.md` with props off, then fly the mission checklist.
6. **Go BVLOS legally** — [§8 of the guide](docs/guide.md#8-how-to-obtain-an-faa-part-107-bvlos-waiver-10731) walks the FAA § 107.31 waiver process end to end.

## Safety & Legal

- ⚠️ Always remove props before bench-testing servos, the winch, or the electromagnet.
- ⚠️ The 1N4007 flyback diode across the electromagnet is **mandatory** — do not power the magnet without it.
- Operating this drone Beyond Visual Line of Sight in the US requires an approved FAA waiver (§ 107.31). This repository is engineering documentation, **not** legal advice or operating authorization.
- Assume you already own: an ExpressLRS 2.4 GHz TX, a LiPo/LiHV balance charger, a soldering iron, and a 3D printer (PLA+/PETG/TPU).

## License

MIT — see [LICENSE](LICENSE).
