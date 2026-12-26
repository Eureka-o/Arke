# Local Arke 0.15.1 (modified build)

This branch merges [upstream Arke v0.15.1](https://github.com/Koimsurai/Arke/releases/tag/v0.15.1) (`cbfdc017`, released 2026-12-26, Copyright (C) 2026 Koimsurai) with the previous local branch `local/v0.15.0-issues-2157-2158` (`345825b9`).

The local patches were carried forward on 2026-12-27. The context menu can keep 0, 1 or 2 standby hosts (#2157). Optional DirectX device release waits 0, 2 or 30 seconds after the last window closes and the GPU is idle (#2158). Existing settings and defaults are preserved. The Windows platform also includes the upstream message handler for drag and drop.

The [Windows workflow](.github/workflows/build-x64.yml) runs `cargo nextest run --locked --workspace --profile ci` and builds the optimized x64 portable executable and Inno Setup installer. Both jobs must pass before the workflow checks the SHA-256 hashes again and publishes `v0.15.1-local` with `--latest=false`. This modified build has no automatic update source. Hardware-specific GPU behavior and memory use require real-device testing.
