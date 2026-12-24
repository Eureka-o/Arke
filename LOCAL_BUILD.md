# Local Arke 0.15.0 (modified build)

This branch merges upstream Arke `v0.15.0` (`b5cf70eb`, released 2026-12-24; Copyright (C) 2026 Koimsurai) with the previous local branch `local/v0.15.0-rc.1-local.2-issues-2157-2158` (`278912ce`).

Local additions (modified 2026-12-24): menu-host standby capacity (0/1/2, #2157) and optional idle DirectX device release (0/2/30 seconds, #2158). Their stored settings, upstream settings migration, `follow_background_tuning` observer, settings panel rows, multi-language translations, and `source_checks` inventory entries are all preserved.

The Windows GitHub Actions workflow (`.github/workflows/build-x64.yml`) runs the full native Windows workspace test job (`cargo nextest run --locked --workspace --profile ci`), builds the optimized x64 portable executable and Inno Setup installer, verifies SHA-256 hashes, and publishes `v0.15.0-local` (with `--latest=false`). No automatic update source is configured for this modified build. The official version remains untouched. Physical GPU memory measurements and hardware-specific behavior still need real-device verification.
