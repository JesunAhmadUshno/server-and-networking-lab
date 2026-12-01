# Monitoring fault-injection test, 2026-12-01

System under test: the Dell PowerEdge R610 monitoring stack (Prometheus, Grafana, Alertmanager, node_exporter, blackbox_exporter), deployed 2026-11-29.

Purpose: prove the stack detects a real failure, not just displays metrics.

## Baseline

Recorded 2026-12-01 at about 04:18 EST, before any fault:

- 8 of 8 Prometheus targets up: prometheus, node, five blackbox TCP probes, one blackbox HTTP probe.
- 0 alerts firing.
- Scrape interval 15 seconds.

## Fault injected

The r610-node-exporter container was stopped at about 04:20 EST.

## Observed

- Prometheus reported the node target down (up = 0).
- The Grafana R610 NOC Overview board showed Host DOWN and the node-based panels emptied.
- All other targets stayed up. The server itself stayed reachable (SSH and Cockpit probes green).

## Gap found

No alert rule covered a down target. The failure was visible on the dashboard, but nothing would have notified anyone. Finding this gap was the point of the test.

## Fix applied

- New alert TargetDown added to prometheus/alert_rules.yml: expr up == 0, for 1m, severity critical.
- The rules file was backed up first (alert_rules.yml.bak-2026-12-01).
- The file was validated with promtool before loading: 8 rules, SUCCESS.
- Prometheus was restarted to load the rule.

## Proof

With node_exporter still stopped, TargetDown entered the firing state in Prometheus and arrived as an active alert in Alertmanager.

## Recovery

node_exporter was restarted. Verified after recovery:

- All 8 targets back to up = 1.
- Alerts resolved: 0 firing.
- Node metrics flowing again (node_cpu_seconds_total returning series).

## Result

PASS, with one real gap found and closed during the test.

## Known limits after the test

- Alertmanager has no delivery receiver configured yet. Alerts are visible in Prometheus, Alertmanager and Grafana, but are not sent anywhere. Choosing a destination is an open decision.
- The port 9001 probes (Penpot) report down because Penpot is not running. That is a true reading, documented at deploy time; 9001 stays in the probe set because it is an approved port in the baseline.
