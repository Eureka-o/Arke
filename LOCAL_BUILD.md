# Local Arke 0.15.0 RC 1

This branch merges the official `v0.15.0-rc.1` commit `1bd0a0a736d8354872676a85efdeec7405b2a871` with the previous local branch `local/v0.14.2-issues-2157-2158` (`f394036bd93bbab71ea1e8f48dec8b6b55088dc5`).

Local additions: menu-host standby capacity (0/1/2, #2157) and optional idle DirectX device release (0/2/30 seconds, #2158). Their stored settings and upstream settings migration are both retained. The added settings migration regression test covers defaults, all nine capacity/delay combinations, and invalid values. Czech and Slovak translations are included for the local controls.

The Windows Actions workflow publishes a new **prerelease** only after the full native workspace test job and optimized x64 build both succeed. Artifacts include the portable executable, the Inno Setup installer and SHA-256 checksums. No automatic update source is configured for this local build. The official version remains untouched. The tests do not prove physical GPU-memory reclamation; compare on real hardware before relying on it.
