# TraceScope by FirmwareMine — Official Binary Releases

**TraceScope** is a vendor-neutral **CI timing regression gate**, real-time RTOS trace studio, live FirmwareMine Field/HIL Probe engine, and local `--mcp` AI debugging bridge.

> This repository hosts **official binary releases, quick-start demos, pricing, and public bug reports** for TraceScope. Source code is maintained privately by FirmwareMine.

---

## Try It in 60 Seconds (No Hardware Required)

1. Download **`TraceScope-1.1.0-samples.zip`** and your platform binary from **[Releases](https://github.com/firmwaremine/tracescope-releases/releases/tag/v1.1.0)**.
2. Follow the **[3 Flagship "Bug → Fix → Proof" Demos](FLAGSHIP-DEMOS.md)**:
   - **Demo 1:** 4-in-1 RTOS Bug (`before-buggy.SVDat` → `after-fixed.SVDat`: 2 deadlocks → 0, 30.74 ms priority inversion → 0, low-stack task → 0).
   - **Demo 2:** Live Field HardFault diagnosis (`DecodeFault` → `file.c:line`) & headless `--probe-test` HIL runner.
   - **Demo 3:** Dual-core `ESP32-S3` profiling & clean `exit 0` vs `exit 2` CI regression gate.

---

## Supported Host Platforms (v1.1)

| Host OS | Artifact | Capabilities |
|---|---|---|
| **Windows 10/11 (x64)** | `TraceScope-1.1.0-win-x64-Setup.msi` or `portable.zip` | Full Desktop Studio + live USB probe capture (J-Link, ST-Link, CMSIS-DAP, TI ICDI, OpenOCD/GDB, UART, Field Probe) + CLI & `--mcp` |
| **Linux (x64)** | `TraceScope-1.1.0-linux-x64-cli.tar.gz` | Headless CLI/CI offline trace analysis, diff, trend, policy gating, `--strict-provenance`, and `--mcp` *(Linux GUI & USB capture planned)* |
| **macOS** | Out of scope for v1.1 | Planned for evaluation in a future release |

---

## Licensing & Commercial Pricing

FirmwareMine uses a clear **two-part licence model**:
- **TraceScope (Host Desktop Studio, CLI & MCP):** Proprietary Binary EULA ([EULA.txt](EULA.txt)).
- **FirmwareMine Stack / `PROBE_TRACE` (Target Firmware Library — 15.97 KB Flash, MISRA-C:2012, 100% SEGGER-free):** Dual **GPLv3 / Commercial Firmware Licence**.

| Tier | Target Price *(Public Preview)* | What's Included |
|---|---|---|
| **Community / Evaluation** | **Free** *(no login required)* | Full Windows Desktop Studio, local CLI & `--mcp`, Field/HIL Probe lab mode, offline reports. |
| **Pro / Individual** | **$29 / month** | Priority support, commercial desktop & local AI workflows, FirmwareMine Canvas Pro bundle discount. |
| **Team CI Gate** | **$49 / seat / month** | Commercial CI/CD regression gating (`--report-dir`, `--diff`, `--trend`, `--strict-provenance`, GitHub Action), team onboarding & priority support. |
| **Commercial `PROBE_TRACE` Firmware Licence** | **From $2,500 / product** *(one-time or site licence)* | Commercial non-GPLv3 right to ship clean-room MISRA-C:2012 `PROBE_TRACE` in proprietary/regulated firmware (zero SEGGER code). Protocol & conformance spec: [FIELD-PROBE-PROTOCOL.md](FIELD-PROBE-PROTOCOL.md). Protocol & conformance spec: [FIELD-PROBE-PROTOCOL.md](FIELD-PROBE-PROTOCOL.md). |

To request a Team CI pilot, commercial order form, or `PROBE_TRACE` firmware licence, contact **`contact@firmwaremine.com`** · https://firmwaremine.com.

---

## Quick Start

### Windows (Desktop + CLI)
```powershell
# Verify SHA-256 against SHA256SUMS.txt
Get-FileHash TraceScope-1.1.0-win-x64-Setup.msi -Algorithm SHA256
```
Run the installer and launch **TraceScope** from the Start Menu. *(During Public Preview, click **More info → Run anyway** if SmartScreen prompts while Authenticode signing is being provisioned.)*

### Linux x64 (Headless CI Gate)
```bash
tar -xzf TraceScope-1.1.0-linux-x64-cli.tar.gz -C tracescope
./tracescope/TraceScope --diagnose before-buggy.SVDat
./tracescope/TraceScope baseline.csv --baseline baseline.csv --policy policy.json --report-dir ./report
```

### Optional Vendor Probe Drivers
TraceScope **does not bundle** proprietary vendor probe drivers (SEGGER J-Link, ST-Link USB drivers, OpenOCD). Install official vendor drivers separately when using live USB capture.

- Standalone EULA: [EULA.txt](EULA.txt) · Open-Source Notices: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)
