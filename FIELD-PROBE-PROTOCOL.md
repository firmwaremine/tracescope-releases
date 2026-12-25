# FirmwareMine Field / HIL Probe Wire Protocol Specification (`v1.0` — `TS51`)

**Status:** Canonical host/firmware contract shared between **`firmwaremine/TraceScope`** (`src/TraceScope/FieldProbe.cs`) and **`firmwaremine/Stack`** (`codes/ServiceLayer/Diagnostic/PROBE/src/PROBE_PROTOCOL.h`).

---

## 1. Frame Format (`0xF8 0x8F`)

Every host-to-target and target-to-host packet uses the same framed binary layout over UART (`115200 8N1` default) or TCP:

| Byte Offset | Field | Size | Value / Rule |
|---:|---|---:|---|
| `0` | `FirstHeader` | 1 B | `0xF8` |
| `1` | `SecondHeader` | 1 B | `0x8F` |
| `2` | `Command` | 1 B | Command / Reply opcode (see Section 2) |
| `3` | `Length` | 1 B | Payload length `N` (`0..255`) |
| `4 .. 4+N-1` | `Payload` | `N` B | Big-endian scalars unless noted |
| `4+N` | `Checksum` | 1 B | `sum(frame[2 .. 3+N]) & 0xFF` (8-bit unsigned sum of `Command`, `Length`, and `Payload`) |
| `5+N` | `Footer` | 1 B | `0xFF` |

- **Frame overhead:** `6` bytes (`2` header + `1` command + `1` length + `1` checksum + `1` footer).
- **Resync rule:** On bad header, bad footer (`!= 0xFF`), or checksum mismatch, the receiver discards byte `0` and scans forward for the next `0xF8 0x8F` header.

---

## 2. Command & Reply Opcodes

| Opcode | Direction | Name | Payload |
|---|---|---|---|
| `0x00` | Target → Host | `CmdLogString32` | Target event log (UTF-8/ASCII string) |
| `0x01` | Host → Target | `CmdLogSuspend` | Empty (`N=0`) — pause event logs |
| `0x02` | Host → Target | `CmdLogResume` | Empty (`N=0`) — resume event logs |
| `0x05` | Target → Host | `CmdLogInt32` | Target event log with 32-bit integer value |
| `0x10` / `0x11` | H→T / T→H | `CmdReqKernel` / `CmdRepKernel` | `N=0` / `4 B` (`u16 TasksPerSec`, `u16 TicksPerSec`) |
| `0x12` / `0x13` | H→T / T→H | `CmdReqCpu` / `CmdRepCpu` | `N=0` / `1 B` per core (`0..100%`, `0xFF` unavailable) |
| `0x14` | Host → Target | `CmdOsException` | `N=0` — trigger OS exception dump |
| `0x15` / `0x16` | H→T / T→H | `CmdSetEpoch` / `CmdRepEpoch` | `4 B` big-endian UTC Unix seconds |
| `0x20` / `0x21..0x27` | H→T / T→H | `CmdReqTasks` / `CmdRepTask*` | Task snapshots (32/16-bit Flash/RAM/NoName, `0x27` = NoTask) |
| `0x30` / `0x31..0x37` | H→T / T→H | `CmdReqQueues` / `CmdRepQueue*` | Queue snapshots (`0x31` 32-bit Flash-named = `15 B`: `u8 Id`, `u32 NameAddr`, `u16 Capacity`, `u16 Used`, `u16 ElemSize`, `u32 Handle`; `0x32` 16-bit Flash-named = `11 B`; `0x37` = NoQueue) |
| `0x40` / `0x41..0x47` | H→T / T→H | `CmdReqSemaphores` / `CmdRepSem*` | Semaphore snapshots (`0x47` = NoSem) |
| `0x50` / `0x51..0x57` | H→T / T→H | `CmdReqEventFlags` / `CmdRepFlag*` | Event flag snapshots (`0x57` = NoFlag) |
| `0x60` / `0x61..0x63` | H→T / T→H | `CmdReqHeap` / `CmdRepHeap*` | Heap snapshots (`0x63` = NoHeap) |
| `0x80` / `0x81..0x87` | H→T / T→H | `CmdReqMBoxes` / `CmdRepMBox*` | Mailbox snapshots (`0x87` = NoMBox) |
| `0x90` | Host → Target | `CmdReqTests` | `N=0` — list registered HW/HIL tests |
| `0x91` | Host → Target | `CmdRunTest` | `2 B` big-endian `u16 TestId` |
| `0x92..0x98`, `0x9A` | Target → Host | `CmdRepTest*` / `CmdTest*Question` | Test count, info, PASS/FAIL status + line number, interactive manual prompt |
| `0x99` | Host → Target | `CmdTestAnswer` | `1 B` (`0x01` = PASS/Yes, `0x00` = FAIL/No) |
| `0xFD` | Target → Host | `CmdExceptionInfo` | `120 B` Cortex-M fault dump (`R0–R12`, `SP`, `LR`, `PC`, `PSR`, `CFSR`, `HFSR`, `DFSR`, `MMAR`, `BFAR`, `AFSR`, `ICSR`, task metadata) |

---

## 3. Canonical Conformance Vectors (Verified in CI `Phase 6.19`)

| Vector | Purpose | Exact Wire Bytes (Hex) |
|---|---|---|
| **V1** | `CmdReqKernel` (`0x10`, `N=0`) | `F8 8F 10 00 10 FF` |
| **V2** | `CmdSetEpoch` (`0x15`, `epoch=1700000000` / `0x6553F100`) | `F8 8F 15 04 65 53 F1 00 C2 FF` |
| **V3** | `CmdRunTest` (`0x91`, `testId=7` / `0x0007`) | `F8 8F 91 02 00 07 9A FF` |
| **V4** | `CmdTestAnswer` (`0x99`, `PASS=1`) | `F8 8F 99 01 01 9B FF` |
| **V5** | `CmdRepKernel` (`0x11`, `Tasks/s=660`, `Ticks/s=1000`, big-endian) | `F8 8F 11 04 02 94 03 E8 96 FF` |
| **V6** | `CmdRepQueue32Flash` (`0x31`, `N=15`, `Id=1`, `Name=0x0800A120`, `Cap=8`, `Used=2`, `Elem=4`, `Handle=0x20000D70`) | `F8 8F 31 0F 01 08 00 A1 20 00 08 00 02 00 04 20 00 0D 70 B5 FF` |

> Checksum formula check for **V2**: `(0x15 + 0x04 + 0x65 + 0x53 + 0xF1 + 0x00) & 0xFF = 0x1C2 & 0xFF = 0xC2`.

---

## 4. `PROBE_TRACE` Build Identity (`SYSDESC`) Provenance Convention (`TS09`)

When using `PROBE_TRACE` (`PROBE_vTraceInit`), set `ps8BuildId` and `ps8BoardName` in `PROBE_strTraceConfigType` — or pass `-DPROBE_TRACE_BUILD_ID="\"<git-sha>\""` and `-DPROBE_TRACE_BOARD_NAME="\"<board>\""` at compile time (`PROBE_TRACE.c` falls back to those `PROBE_TRACE_CFG.h` macros whenever the struct fields are `STD_NULL`). `PROBE_TRACE` automatically emits:

```text
V=PROBE_TRACE-1.1.0,B=<build_id>,M=<board_name>
```

> **Encoding constraint:** `TraceScope` splits `SYSDESC` key/value pairs on `,` (comma). `N=`, `D=`, `O=`, `B=`, `M=`, and `V=` values **must not contain commas** (use `-`, `_`, or `.` instead).
