# TraceScope by FirmwareMine — Official Binary Releases

**TraceScope** is a vendor-neutral embedded execution studio uniting real-time RTOS trace analysis, Critical-Path Blame CI regression gating, live FirmwareMine Field/HIL Probe debugging, and local MCP AI debugging in one installable desktop & CLI tool.

> This repository hosts **official binary releases, documentation, and public bug reports** for TraceScope. Source code is maintained privately by FirmwareMine.

---

## Supported Host Platforms (v1.1)

| Host OS | Artifact | Capabilities |
|---|---|---|
| **Windows 10/11 (x64)** | `TraceScope-1.1.0-win-x64-Setup.msi` or `TraceScope-1.1.0-win-x64-portable.zip` | Full Desktop Studio + live USB probe capture (J-Link, ST-Link, CMSIS-DAP, TI ICDI, OpenOCD/GDB, UART, Field Probe) + CLI & `--mcp` |
| **Linux (x64)** | `TraceScope-1.1.0-linux-x64-cli.tar.gz` | Headless CLI/CI offline trace analysis, diff, trend, policy gating, and `--mcp` *(Desktop GUI & USB capture planned for a future release)* |
| **macOS** | Not yet supported in v1.1 | Planned for evaluation in a future release |

---

## What Real Embedded Problems TraceScope Solves

1. **Random deadline misses & priority inversions** — Critical-Path Blame decomposes delays by contributor (mutex holder, preempting task, ISR storm) and jumps straight to the exact event.
2. **Silent CI latency regressions** — Run `TraceScope --diff-baseline` / `--report-dir` in CI to fail builds (`exit 2`) and emit HTML, PDF, JSON, and Markdown PR summaries.
3. **Field crashes without halting SWD** — Connect Field/HIL Probe (`0xF8 0x8F`) over UART/TCP to inspect live tasks, heaps, event logs, and Cortex-M HardFault dumps resolved to `.elf` file & line.
4. **AI-assisted firmware debugging** — Point Claude, Cursor, or any MCP client at `TraceScope --mcp` to query events, diagnose traces, and inspect live targets.

---

## Quick Start

### Windows (Desktop + CLI)
1. Download `TraceScope-1.1.0-win-x64-Setup.msi` (or portable ZIP) from the [Releases](https://github.com/firmwaremine/tracescope-releases/releases) page and verify its hash against `SHA256SUMS.txt`.
2. Run the installer and launch **TraceScope** from the Start Menu.
3. Open any `.SVDat` / `.csv` trace recording or connect a supported debug probe (**Start F5**).

### Linux x64 (Headless CLI / CI)
```bash
tar -xzf TraceScope-1.1.0-linux-x64-cli.tar.gz -C tracescope
./tracescope/TraceScope --diagnose recording.SVDat
./tracescope/TraceScope recording.SVDat --report-dir ./report
./tracescope/TraceScope --mcp
```

### Optional Vendor Probe Drivers
TraceScope **does not bundle** third-party probe binaries. To use live USB capture on Windows, install your probe vendor's official drivers (e.g., SEGGER J-Link Software Pack, ST-Link USB drivers, or OpenOCD).

---

## Licensing & Legal
- Licensed under the standalone FirmwareMine TraceScope End User License Agreement ([EULA.txt](EULA.txt)).
- Third-party open-source notices are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
- Contact: `contact@firmwaremine.com` · https://firmwaremine.com
