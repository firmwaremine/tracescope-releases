# TraceScope — 3 Flagship "Bug → Fix → Proof" Demos

Every demo below uses **real hardware captures** and **reproducible CLI / MCP commands** (no hardware required to try them — download `TraceScope-1.1.0-samples.zip` from [firmwaremine/tracescope-releases](https://github.com/firmwaremine/tracescope-releases/releases/tag/v1.1.0)).

---

## Demo 1: Catch & Prove the Fix for a 4-in-1 RTOS Bug (Deadlock + Priority Inversion + Stack Overflow + Queue Full)

**Hardware:** STM32F303RE (FreeRTOS, ST-Link SWD + TSP1 compressed RTT, 0 overflows)  
**Files:** `before-buggy.SVDat` (78,073 events, 12.031 s) → `after-fixed.SVDat` (77,572 events, 12.035 s)

### 1. Run TraceScope Diagnose on the Buggy Firmware
```powershell
TraceScope --diagnose before-buggy.SVDat
```
**Actual Output:**
```text
TRACESCOPE DIAGNOSE — FAIL
Recording: before-buggy.SVDat | Events: 78,073 | Duration: 12.031 s | Overflows: 0

Recommended Fixes:
  [HIGH/DEADLOCK] Lock ordering (Circular wait): Enforce a strict global mutex acquisition order across participating tasks (diagLow → diagHigh → diagLow · deadlock risk until timeout or release).
  [HIGH/PRIORITY_INVERSION] Priority inversion (diagHigh): Use a priority-inheriting mutex (xSemaphoreCreateMutex / k_mutex_init), minimize work inside the lock, or raise the lock-holding task's priority.
  [HIGH/STACK_OVERFLOW_RISK] Stack headroom (diagLow): Only 78 free words remain out of 384. Increase task stack to at least 512 words or move large local buffers off the stack.
  [MEDIUM/QUEUE_FULL] Queue backpressure (0x200050A8): Increase queue depth, raise consumer task priority, or switch to batch/DMA transfer so producers do not drop messages.

Low Stack Tasks: 1 | Kernel Alerts: 8
```

### 2. Apply the Fix (Human or AI Agent via `TraceScope --mcp`)
- Enforce consistent mutex acquisition order (`diagLow` / `diagHigh`)
- Switch to priority-inheriting mutex (`xSemaphoreCreateMutex`)
- Increase `diagLow` stack from `384` → `512` words & increase queue depth

### 3. Verify & Diff Before vs. After
```powershell
TraceScope --diagnose after-fixed.SVDat
TraceScope --diff-baseline before-buggy.SVDat --diff-current after-fixed.SVDat --diff-dir ./diff-proof
```
| Metric | Before (`before-buggy.SVDat`) | After (`after-fixed.SVDat`) | Result |
|---|---:|---:|---|
| Verdict | **FAIL** | **REVIEW** (0 failures) | Fixed |
| Circular Wait / Deadlocks | **2** (`50 ms` timeout stalls) | **0** | Fixed |
| Priority Inversions | **1** (`30.74 ms` stall on `diagHigh`) | **0** | Fixed |
| Low-Stack Tasks | **1** (`diagLow`: `78/384` free words) | **0** | Fixed |
| Kernel Alerts | **8** | **0** | Fixed |

---

## Demo 2: Diagnose a Field Crash (HardFault) & Run Automated HIL Tests Without Halting SWD

**Hardware:** STM32F303RE running FirmwareMine Field Probe (`0xF8 0x8F` over UART `COM3 @ 115200` or TCP)

### 1. Live Snapshot & Decoded Cortex-M Fault Diagnosis (CLI or AI MCP)
```powershell
TraceScope --probe-snapshot COM3 --baud 115200 --elf stm32f303re-field-probe.elf --json
```
- **In Desktop GUI (`Ctrl+2`):** Incoming Cortex-M `0xFD` fault dumps **auto-focus `Exceptions / Faults`**, decode `CFSR`/`HFSR`/`BFAR`/`MMAR`, and resolve `PC`/`LR` straight to `file.c:line` via the linked `.elf`. Any task with `≤ 10%` free stack turns **crimson red** in `OS Tasks`.
- **In AI Agent (`probe_exceptions` MCP / `--probe-snapshot --json`):** Emits structured `diagnosis`:
  ```json
  {
    "FaultType": "Precise Data BusFault",
    "LikelyCause": "NULL pointer dereference (BFAR=0x00000000) in task 'consumer_tid'",
    "Location": "consumer_entry @ main.c:104 (PC=0x08001234)",
    "ActiveFlags": ["PRECISERR", "BFARVALID", "HFSR.FORCED"],
    "Recommendation": "Add NULL check on pointer before dereferencing at consumer_entry @ main.c:104."
  }
  ```

### 2. Automated On-Target Driver / HIL Verification in CI
```powershell
TraceScope --probe-test COM3 --baud 115200 --auto-yes --json
# Exit code 0 = all hardware tests PASS; Exit code 2 = at least one FAIL (with exact file & line)
```

---

## Demo 3: Dual-Core Profiling (`ESP32-S3`) & Automated CI Performance Regression Gating

**Hardware:** Dual-Core ESP32-S3 (`esp32s3-dualcore.SVDat`, 38,560 events across Core 0 + Core 1) + CI Policy Gate (`examples/performance/`)

### 1. Profile Dual-Core Execution & Cross-Core Latency
```powershell
TraceScope --diagnose esp32s3-dualcore.SVDat
```
**Actual Output:** Pinpoints `SensorCore0` (`1,782 µs` self-execution spike), `WorkerCore1` (`1,490 µs` ready delay), `TelemetryCore1` (`1,398 µs` spike), and `FROM_CPU_INTR0`/`FROM_CPU_INTR1` cross-core interrupts — ready for profiling **FirmwareMine Canvas** LVGL dashboards on **Tier 1 `ESP32-S3 CrowPanel`** (`CV03`).

### 2. Gate Every Pull Request in GitHub Actions (Linux x64 CLI)
```bash
# Baseline passes (exit 0)
./TraceScope baseline.csv --baseline baseline.csv --policy policy.json --report-dir ./out-base
# Regression fails CI automatically (exit 2: Deadline + Budget + Regression)
./TraceScope regression.csv --baseline baseline.csv --policy policy.json --report-dir ./out-reg
```
Generates self-contained `performance.html`, `performance.pdf`, `performance.json`, and `performance.md` ready to post directly as a GitHub PR comment.
