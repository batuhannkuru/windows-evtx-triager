# windows-evtx-triager

Python CLI tool planned for quick triage of exported Windows Event Log (`.evtx`) files to surface common attacker activity without loading a full SIEM.

## Status

`In Development` — defining detection rules and CLI structure.

## Target Event IDs

- **Brute-force / Auth:** `4624`, `4625`
- **Process & PowerShell:** `4688`, `4104`
- **Account & Persistence:** `4720`, `4732`, `7045`

## Planned Output

- Console summary sorted by timestamp and frequency
- Markdown / JSON triage report with MITRE ATT&CK tags
