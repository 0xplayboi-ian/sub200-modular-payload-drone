# Mission Execution Checklists

## Outbound Mission (Module A — Drop Pod)

1. [ ] Confirm Module A mounted, 4-pin connector seated, pin locked (AUX2 Mid).
2. [ ] Arm in `ANGLE` or `NAV POSHOLD`.
3. [ ] Climb to cruise altitude (20–40 m AGL).
4. [ ] Fly/upload waypoint mission to drop zone.
5. [ ] At target: toggle **AUX2 High** → document tube released.
6. [ ] Trigger `NAV RTH` → return to base, auto-land and disarm.

## Turnaround

1. [ ] Disarm, unplug battery.
2. [ ] Unclip Module A → slide on Module B → seat 4-pin connector.
3. [ ] Install fresh 4S LiHV pack.
4. [ ] Confirm winch tether fully reeled up (AUX2 Mid) and magnet OFF (AUX3 Low).

## Inbound Mission (Module B — Winch + Magnet Pickup)

1. [ ] Fly to pickup target; enter `NAV POSHOLD` at ~1.2 m AGL.
2. [ ] **AUX3 High** → energize electromagnet.
3. [ ] **AUX2 High** → lower winch until the alignment funnel seats onto the target tube's steel washer (tolerates ±15 mm hover drift).
4. [ ] Confirm magnet holds load.
5. [ ] **AUX2 Low** → reel up; **AUX2 Mid** → stop at travel height.
6. [ ] Fly back to base, auto-land, disarm, release load (AUX3 Low).

## In-Flight Aborts

- Cell voltage < warning threshold (3.55 V/cell, or 3.62 V/cell at altitude) for 3 s → automatic RTH via logic condition.
- RC signal loss > 1.5 s → INAV failsafe: RTH at 30 m AGL, land at home.
- Critical voltage 13.4 V pack (3.35 V/cell) → forced controlled descent.
- Pendulum oscillation on winch: verify tether ≤ 1.5 m, reduce winch descent rate.
