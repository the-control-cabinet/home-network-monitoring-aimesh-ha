# Changelog

## [1.2.2] - 2026-12-09 (batch 34, repo review)
- README: dated "Where it stands (9 Dec 2026)" line added.

## [1.2.1] - 2026-12-01 (batch 22)
- Status: the ESP connection stalls row closed (the cause was Home Assistant and message rate, not the network); status moved from the title.

## [1.2.0] - 2026-12-01
- Doc 06 update: the plant board's stalls were Home Assistant and message rate, not Wi-Fi; client binding to a node (tried, removed); reading locally administered MACs.

## [1.1.0] - 2026-11-26
- New doc 06: ESP connection stalls (session drops with no Wi-Fi events in the router log, strong signal, one access point) and the router's self-restart on 22 Nov caught by its uptime sensor; next steps.
- README: status, results, documents, lessons, roadmap.

## [1.0.1] - 2026-11-03
- README expanded: status at a glance, why it matters for building controls, architecture, before/after, points with alarm bands, key decisions, results so far, how it was done, configuration files, lessons, skills, roadmap.

## [1.0.0] - 2026-11-02
### Added
- Architecture and decision record (standalone APs to AiMesh with Ethernet backhaul; per-node channel planning not offered on these models; hybrid rejected).
- Conversion runbook with the pitfalls met (node firmware mismatch, node pages managed from the router, DHCP reservations by Ethernet MAC, separate SSIDs carried through).
- Channel-sharing trial method and record sheet (baseline pending).
- Home Assistant integration notes, signal and node cards, weak-signal and AP-offline alerts, diagnostic templates.
