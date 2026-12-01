# Ollama — Windows Portable

![version](https://img.shields.io/badge/version-v0.40.19-blue?style=flat-square) ![platform](https://img.shields.io/badge/platform-Windows_10_%7C_11-0078D6?style=flat-square) ![license](https://img.shields.io/badge/license-MIT-green?style=flat-square) ![status](https://img.shields.io/badge/status-unofficial-orange?style=flat-square)

> **Unofficial package.** Not affiliated with the Ollama maintainers. Upstream project: [ollama/ollama](https://github.com/ollama/ollama).

**Version:** `v0.40.19` · **Platform:** Windows x64

**Ollama** runs quantized LLMs on your own machine and exposes them through a local REST API that is wire-compatible with OpenAI's SDKs. It handles model pulling, GPU offload and a tray app that keeps the server alive.

This repository collects the **Windows** packages of **v0.40.19**: a fully portable ZIP (no admin rights, no PATH changes) and the regular per-user installer, named clearly for direct download.

## Download

| Asset | Type | Architecture | Notes |
|---|---|---|---|
| `Ollama-0.40.19-portable-x64.zip` | Portable ZIP | x64 | No installation, no admin rights |
| `Ollama-0.40.19-setup-x64.exe` | Installer EXE | x64 | Per-user install, Start menu entry |

## Requirements

- Windows 10 22H2+ or Windows 11
- 8 GB RAM for 3B models, 16 GB+ for 7–8B, 32 GB+ for 13B+
- GPU optional but strongly recommended (CUDA/ROCm/Vulkan)
- Disk: 5–40 GB per model

## Portable: how to run

1. Download and extract `-portable-x64.zip` to e.g. `C:\Tools\ollama`.
2. Set `OLLAMA_MODELS` to a drive with free space if `C:` is small: `setx OLLAMA_MODELS D:\models`.
3. Start `ollama.exe serve` from that folder (or `ollama app.exe` for the tray icon).
4. In another terminal: `ollama run qwen3:8b`.
5. Point your client at `http://127.0.0.1:11434/v1`.

## Installer: how to install

1. Download `-setup-x64.exe` and run it (user-level install, no admin prompt).
2. The tray icon appears and the server binds to `127.0.0.1:11434`.
3. Open a terminal and run `ollama run qwen3:8b`.

## Notes and gotchas

- The portable ZIP does **not** register autostart — create a shortcut if you want the tray app at login.
- Uninstall the installer version before switching to the portable one; both share `%LOCALAPPDATA%\Ollama`.
- Keep `OLLAMA_HOST=127.0.0.1` on laptops — the default binds localhost, which is what you want.

## SmartScreen / antivirus

These packages are unsigned, so Windows may show *"Windows protected your PC"* on first run. Click **More info → Run anyway**. If your antivirus flags a file, temporarily exclude the folder and check that you downloaded it from this repository's releases page.

## Versioning

Release tags match the upstream version they correspond to. A newer upstream release gets a new tag here; nothing else changes.

## License and trademarks

MIT — full text in [`LICENSE-NOTICE.md`](LICENSE-NOTICE.md).

All product names and logos belong to their owners. This repository only redistributes unmodified binaries of [ollama/ollama](https://github.com/ollama/ollama) under its license.

## Related

- Upstream repository: https://github.com/ollama/ollama
- Official website: https://ollama.com

---

<sub>Mirror maintained for convenience. Found a bug that also exists upstream? Report it there — but mention this repository so it can be reproduced.</sub>
