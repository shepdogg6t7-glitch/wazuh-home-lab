# Detections

Evidence from Wazuh attack tests on VM 100 (`ubuntu-server`, `192.168.0.248`).

## Layout
Each test goes in `detections/<YYYY-MM-DD>-<attack-name>/` containing:
- `alerts.json` / `alerts.csv` — raw Wazuh alerts
- `screenshot.png` — dashboard/alert view
- `response.md` — what fired, what you did, tuning notes

## Rule
Commit and push evidence BEFORE rolling back VM 100.
Rollback reverts Wazuh logs/DB and any unpushed files.
