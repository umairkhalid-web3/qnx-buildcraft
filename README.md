# QNX 8.0 BuildCraft Studio

**Interactive QNX Neutrino RTOS 8.0 IFS Buildfile Generator, Dependency Linter & Codelab**

- **Live Web App:** https://       umairkhalid-web3.github.io/qnx-buildcraft/

- **Hackathon Track:** Best Developer Tooling & Host Tools + Best Codelab / Tutorial (QNX Global Hackathon 2026)

## What It Does
1. **IFS Buildfile Studio:** Generates valid QNX 8.0 `.build` Image File System scripts for `x86_64` (QEMU) and `aarch64le` (Raspberry Pi 4 / ARM64) targets.
2. **Real-Time Dependency Linter:** Automatically checks QNX 8.0 service dependencies (`io-sock`, `dhclient`, `qconn`, `slogger2`) and estimates IFS binary size.
3. **QCC Cross-Compile Generator:** Outputs a ready-to-build `Makefile` using QNX 8.0's `qcc` compiler wrapper and a starter real-time C application (`main.c`) using `ChannelCreate` and `MsgReceivePulse`.
4. **Interactive QNX 8.0 Codelab:** Step-by-step host-to-target guide from `qnxsdp-env.sh` to `mkifs` and booting in `qemu-system-x86_64`.
