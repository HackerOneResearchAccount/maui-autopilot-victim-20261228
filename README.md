# MAUI Autopilot canary (victim side)

This repository is a researcher-owned canary for VULN-334658. It uses the real
`autopilot-conflicts.yml`, `autopilot-conflicts.js` and `maui-expert-autopilot.lock.yml`
from `dotnet/maui` (only the repository guard in the conflict workflow is changed to this
canary, and the compiled Copilot model id is set to `gpt-4.1` because the victim's
Copilot plan does not include `gpt-6.2-sol`). No production repository is touched.

Rerun trigger: 2026-12-28T20:54:27Z
