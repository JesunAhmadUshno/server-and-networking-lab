# 90-day advancement drill plan

Window: 2026-12-01 to 2027-03-01. One drill or build per week.

Rule for every week: pass criteria are written before the drill runs, the result is recorded in this repo as a dated file, and a fail is recorded as a fail with the fix named. No silent weeks: a missed week is logged as missed.

## Level 1: finish the system (weeks 1 to 2)

- Week 1 (Dec 1): fault-injection test of record. DONE, see MONITORING-FAULT-TEST-2026-12-01.md. Plus: wire the Alertmanager delivery receiver. Pass: a test alert arrives at the chosen destination within 5 minutes of firing. Status: receiver still open, destination decision pending.
- Week 1 (Dec 1): restore drill on the pre-perc backup. DONE at file level: tarball extracted cleanly, 25 files, sha256 4568177d3cddd330f909c33ee4e24ef412d8c81df273e313ae787b5e1dcc3a58.
- Week 2 (Dec 8): restore drill on a nightly backup (needs one sudo sitting; the nightlies are root-only), and install the staged snapshot capture timer so the drift score runs on live evidence instead of the 2026-11-08 capture. Pass: one nightly restored to a scratch target and verified; snapshot age under 24 hours on the board.

## Level 2: close the named networking gaps (weeks 3 to 6)

- Week 3 (Dec 15): VLAN segmentation of the lab network. Pass: at least two VLANs live, one host moved, connectivity matrix recorded before and after.
- Week 4 (Dec 22): WireGuard mesh across the fleet, documented in this repo. Pass: every fleet node reachable over the mesh; keys never leave their host.
- Week 5 (Dec 29): BGP lab with FRRouting in containers. Pass: two autonomous systems peered, one route advertised, then the session broken on purpose and the reconvergence timed and recorded.
- Week 6 (Jan 5): Cisco IOS config repo started. Pass: running configs of the lab devices versioned in git with secrets removed, plus one change made through the repo and verified live.

## Level 3: observability depth (weeks 7 to 10)

- Week 7 (Jan 12): Loki log pipeline live. Pass: the ErrorSpike alert runs on a real log error rate instead of snapshot math; one induced error burst fires it.
- Week 8 (Jan 19): disk-full fault test. Pass: DiskPressure fires before the disk is full, and the recovery steps are written from the drill, not from memory.
- Week 9 (Jan 26): one SLO for one named service, with an error budget on a dashboard. Pass: the budget number moves when a fault is injected, and the math is shown in the record.
- Week 10 (Feb 2): Ansible rebuild of the monitoring stack from zero on a scratch target. Pass: one command rebuilds it; the rebuilt stack passes the same 8-target check as production.

## Level 4: proof in public (weeks 11 to 13)

- Week 11 (Feb 9): wrong-firewall-rule fault test against the live snapshot capture. Pass: the drift checker scores below 10 and names the wrong rule; the fix restores 10 of 10.
- Week 12 (Feb 16): public write-ups of the three strongest drills. Pass: three posts published, each linking its dated record in this repo.
- Week 13 (Feb 23): teach one session (GDG chapter or a community group) from the drill records. Pass: session held, questions logged, gaps found while teaching added to this plan as new drills. Closes with the 90-day review: drills run, drills passed, drills failed, counts only.
