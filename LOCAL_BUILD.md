# Local Arke 0.15.0 RC 1 (sync `integ/0.15`)

This branch merges upstream Arke `integ/0.15` (`8d0c93b6`, 8 commits ahead of `v0.15.0-rc.1` `1bd0a0a736d8354872676a85efdeec7405b2a871`) with the previous local branch `local/v0.15.0-rc.1-issues-2157-2158` (`8f6b2eddb6d38cf3a3edd03c375ab5acd9fcb1de`).

Local additions: menu-host standby capacity (0/1/2, #2157) and optional idle DirectX device release (0/2/30 seconds, #2158). Their stored settings, upstream settings migration, `follow_background_tuning` observer, settings panel rows, Czech/Slovak/etc. translations, and `source_checks` inventory entries are all preserved.

This release (`0.15.0-rc.1-local.2`) is cross-compiled directly on a Linux cloud server using `cargo-xwin` (Rust 1.100.0, `x86_64-pc-windows-msvc`, fat LTO release profile, static CRT, HLSL shaders compiled via official `fxc.exe` under Wine, installer packaged with Inno Setup 6.7.4 under Wine) rather than GitHub Actions. No automatic update source is configured for this local build. The official version remains untouched. Physical GPU memory measurements and hardware-specific behavior still need real-device verification.
