# Pre-Flight & Bench Checklist

## 1. Bench Check (props OFF)

- [ ] GPS locks **10+ satellites**; compass heading matches magnetic north in the Setup tab.
- [ ] **Module A** slid on, 4-pin connector seated:
  - [ ] AUX2 Low/Mid (1000/1500 µs) → drop pin locks closed.
  - [ ] AUX2 High (2000 µs) → pin retracts fully.
- [ ] **Module B** slid on, 4-pin connector seated:
  - [ ] AUX2 Low/Mid/High → winch Up / dead-stop / Down.
  - [ ] AUX3 High → electromagnet grabs a steel washer firmly.
  - [ ] AUX3 Low → releases cleanly with **zero residual stickiness**.
- [ ] Electromagnet tether has the 1N4007 flyback diode installed (cathode stripe → +5V).

## 2. Weight & Balance

- [ ] Attach the rolled 50–100 g document tube.
- [ ] Lift by center top plate → drone balances level. Slide battery fore/aft to trim CoG.
- [ ] Confirm AUW is within 271–371 g envelope.

## 3. Configuration

- [ ] Battery: cell count 4, capacity 1100 mAh, warning 3.55 V/cell, min 3.30 V/cell.
- [ ] Failsafe: RTH, min distance 50 m, RTH altitude 30 m, land after RTH ON.
- [ ] **High-altitude sites (~7,500 ft):** warning 3.62 V/cell, `nav_mc_hover_thr` tuned after a test hover (1550–1600).
- [ ] Arming minimums: ≥10 satellites, HDOP < 1.5.
- [ ] Geofence boundaries programmed and verified.
- [ ] Anti-collision strobe installed and visible (3 statute miles for BVLOS ops).

## 4. Regulatory (before any BVLOS flight)

- [ ] Part 107 Remote Pilot Certificate current.
- [ ] Drone registered on FAADroneZone; Remote ID module serial listed.
- [ ] Airspace check: Class G, or LAANC/authorization for controlled airspace.
- [ ] Operating inside the boundaries of an approved § 107.31 waiver (if applicable).
