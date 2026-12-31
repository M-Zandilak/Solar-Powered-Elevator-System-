# MDP-ELV Panel Schedule (NEC Update)

Updated panel schedule for the 20 kW solar PV, BESS, and elevator emergency rescue microgrid project. This revision adapts the schedule from the earlier IEC-based draft to a **NEC 208Y/120V, 3-phase, 4-wire** configuration.

## Panel Summary
- **Panel ID:** `MDP-ELV`
- **System / Bus:** `208Y/120V`, 3-phase, 4-wire, `100A` main bus, `10kAIC`
- **Sources (feeds):** `CB1` (90A/3P, 25 kVA PV), `CB2` (90A/3P, 20 kVA BESS PCS Swing)
- **Loads:** `CB3` (80A/3P, 18.5 kVA `3VF VFD/ESU/MTR-1`), `CB4` (20A/1P, 500 VA ERS Chg 120V), `CB5` (20A/1P, 2,000 VA Car Ltg/GFCI/Ctrl)

## Notes & Tool Caveat
- **Source vs. Load Accounting:** The online PanelLabel summary sums `CB1` and `CB2` together with loads (`183%` / `66,000 VA` artifact). In actual operation, `CB1` and `CB2` are sources, and bus load evaluation centers on `CB3`–`CB5`.
- **Legacy IEC Draft:** Earlier IEC-based files are superseded by this NEC revision and kept out of the main release (or moved to an archive folder if retained).
