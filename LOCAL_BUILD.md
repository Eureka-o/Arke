# Local Arke 0.15.2 (modified build)

This branch merges [upstream Arke v0.15.2](https://github.com/Koimsurai/Arke/releases/tag/v0.15.2) (`a49b6f81`, released 2026-12-28, Copyright (C) 2026 Koimsurai) with the previous local branch `local/v0.15.1-issues-2157-2158` (`5a6e17b1`).

The local patches were carried forward on 2026-12-28 and updated on 2026-12-31. The context menu can keep 0, 1 or 2 standby hosts (#2157). Optional DirectX device release waits 0, 2 or 30 seconds after the last window closes and the GPU is idle (#2158). Installed Windows copies also offer an opt-in cold-start folder-opening option (`cold_start_takeover`) that exits after closing the last window while keeping the shell registration, mutually exclusive with `keep_running` and `autostart`. Existing settings and defaults are preserved.

The [Windows workflow](.github/workflows/build-x64.yml) runs `cargo nextest run --locked --workspace --profile ci` and builds the optimized x64 Inno Setup installer. Both jobs must pass before the workflow checks the SHA-256 hash again and replaces `v0.15.2-local` with only the installer and `SHA256SUMS.txt` (`--latest=false`). This modified build has no automatic update source. Hardware-specific GPU behavior and memory use require real-device testing.
