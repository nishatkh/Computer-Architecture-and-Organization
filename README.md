<div align="center">

# WFT-Core32

### A RISC (MIPS32-based) Processor Design & Performance Case Study

Designed and analyzed end-to-end for a wearable fitness tracker —
instruction set → datapath → memory hierarchy → address translation → pipeline performance.

`RISC` · `MIPS32` · `5-Stage Pipeline` · `Direct-Mapped Cache` · `Paging` · `CIS131`

</div>

---

## Table of Contents

- [Overview](#overview)
- [Why a Wearable Fitness Tracker](#why-a-wearable-fitness-tracker)
- [Architecture at a Glance](#architecture-at-a-glance)
- [Instruction Set & Addressing Modes](#instruction-set--addressing-modes)
- [Datapath & Pipeline](#datapath--pipeline)
- [Memory Hierarchy](#memory-hierarchy)
- [Performance Results](#performance-results)
- [Report Structure](#report-structure)
- [Key Specification](#key-specification)
- [Tools Used](#tools-used)
- [Author](#author)
- [Academic Integrity](#academic-integrity)

---

## Overview

**WFT-Core32** is a from-scratch processor design case study written for *Computer Architecture and
Organization (CIS131)*. Rather than answering each topic in isolation, the whole report is built
around one consistent, grounded design target — a battery-powered, sensor-driven **wearable fitness
tracker** — and every architectural decision (ISA, control unit, cache, paging, pipeline) is
justified against that single scenario, then carried through to the next section and checked by
hand.

| | |
|---|---|
| **Course** | Computer Architecture and Organization — CIS131 (Theory) |
| **Assignment** | Processor Design and Performance Analysis Case Study |
| **Term** | Summer 2026 |
| **Institution** | Daffodil International University — Dept. of CIS |

---

## Why a Wearable Fitness Tracker

A fitness tracker spends almost all of its working life doing a handful of repeated jobs — read a
sensor, compare against a limit, update a counter, push a result over BLE — under a hard power
budget. That single constraint drives nearly every choice in the report:

| Decision | Reasoning |
|---|---|
| **RISC over CISC** | The workload is short, repetitive read-compare-store loops, not heavy general-purpose computation. |
| **Hardwired control over microprogrammed** | The control-signal set is small and fixed. |
| **Direct-mapped L1 cache over set-associative** | Per-access energy matters more than a marginal hit-rate gain. |
| **Paging without heavy swapping** | Real-time sensor access can't tolerate flash-backed page faults on the hot path. |

---

## Architecture at a Glance

WFT-Core32 uses a classic **5-stage pipeline**:

```
IF  →  ID  →  EX  →  MEM  →  WB
```

Built on a **32-bit MIPS32-style RISC ISA**, with a **hardwired control unit**, **data forwarding**
for ALU-to-ALU dependencies, and **static not-taken branch prediction** to keep hazard-handling
hardware — and power draw — minimal.

---

## Instruction Set & Addressing Modes

Three fixed-width, 32-bit instruction formats cover the whole ISA:

| Format | Used for | Example in this design |
|---|---|---|
| **R-type** | Register ↔ register ALU ops | Combining accelerometer axis samples, comparing readings |
| **I-type** | Loads/stores, immediates, branches | Reading sensor buffers, `ADDI` thresholds, `BGE` comparisons |
| **J-type** | Unconditional jumps | `JAL Process_Sensor`, calling the BLE packet handler |

Four addressing modes are demonstrated through one connected slice of realistic firmware
(heart-rate threshold check + accelerometer buffer read):

```
immediate  →  register  →  direct / absolute (LUI + ORI)  →  register indirect
```

---

## Datapath & Pipeline

A **single-cycle datapath** is traced through three representative instructions:

| Instruction | Type | Purpose |
|---|---|---|
| `ADD R8, R5, R6` | R-type | Register-register addition |
| `LW R5, 0(R4)` | I-type | Sensor buffer load |
| `BGE R5, R6, High_HR` | Branch | Heart-rate threshold check |

...with a full control-signal table (`RegDst`, `ALUSrc`, `MemRead`, `MemWrite`, `MemtoReg`,
`Branch`, `ALUOp`) driving every multiplexer and enable line.

**Pipeline hazards analyzed, with mitigation strategies:**

| Hazard | Type | Mitigation |
|---|---|---|
| Data hazard (RAW) | Read-after-write | Forwarding / bypassing |
| Control hazard | Branch | Static not-taken prediction |

---

## Memory Hierarchy

A **direct-mapped, 2 KB L1 cache** (16-byte blocks, 128 lines) is chosen specifically for its lower
per-access energy versus a set-associative design.

A worked locality-of-reference trace over five sampling iterations of the accelerometer buffer
(X/Y/Z reads) achieves:

| Metric | Value |
|---|---|
| Total loads | 15 |
| Hits | 14 |
| Misses | 1 (compulsory) |
| **Hit ratio** | **93.3%** |

Spatial and temporal locality account for the rest of the hits after the initial compulsory miss.

---

## Performance Results

**Address translation** — a 32-bit logical address (20-bit VPN + 12-bit offset) is translated to a
physical frame across 256 physical frames in 1 MB of RAM, worked through by hand:

```
0x12345ABC  →  0x05AABC
```

**Pipeline performance**, for a representative 1,000-instruction workload:

| Metric | Value |
|---|---|
| Ideal CPI | 1.00 |
| Load-use hazard penalty | 20 cycles (20 hazards × 1 cycle) |
| Branch misprediction penalty | 20 cycles (10 mispredicts × 2 cycles) |
| **Actual CPI** | **1.04** |
| Clock frequency | 100 MHz |
| **Execution time** | **10.4 µs** (1,000 instructions) |

---

## Report Structure

```
Introduction
Task 1 — Instruction Sets, Addressing Modes, Data Representation
  Q1. ISA & Addressing Modes (R/I/J formats, 4 addressing modes)
  Q2. Number Systems (2's complement, IEEE 754 single precision)
Task 2 — Datapath, Control Unit, Memory Hierarchy
  Q3. Single-Cycle Datapath & Control Unit (hardwired vs. microprogrammed)
  Q4. Memory Hierarchy & Cache Mapping (direct-mapped, locality example)
Task 3 — Address Translation, Pipelining, Performance
  Q5. Paging & Virtual Memory
  Q6. Pipeline Hazards & CPI / Execution Time
  Q7. Overall Design Justification
Conclusion
Annex A — AI Use Disclosure Statement
```

---

## Key Specification

| Feature | Specification |
|---|---|
| Architecture | RISC |
| Instruction set | MIPS32 |
| Register width | 32 bits |
| General-purpose registers | 32 (R0 fixed to zero, R31 = return address) |
| Instruction length | 32 bits, fixed |
| Instruction formats | R-type, I-type, J-type |
| Pipeline | 5 stages — IF, ID, EX, MEM, WB |
| Memory model | Load/store only |
| Integer multiply/divide | Dedicated HI/LO registers (`MFHI`/`MFLO`) |
| Floating point | Coprocessor 1 (COP1), single & double precision |
| L1 cache | 2 KB, direct-mapped, 16-byte blocks |
| Physical RAM | 1 MB, 256 frames, 4 KB pages |
| Reference hardware | Microchip PIC32M family (MIPS32-based, low-power embedded) |

---

## Tools Used

Documented in full in **Annex A** of the report (AI Use Disclosure Statement):

| Tool | Role |
|---|---|
| Claude Sonnet 5 | Main drafting, worked examples, LaTeX formatting |
| ChatGPT (GPT-5) | Early structural brainstorming |
| Google Gemini 2.5 | Second check on IEEE 754 / paging arithmetic |
| Perplexity AI | Source-finding for MIPS32, ADXL345, PIC32M references |
| draw.io | SoC, datapath, and pipeline diagrams |
| Overleaf | LaTeX authoring and compilation |

Every AI-assisted claim was checked against a primary source (MIPS32 ISA manual, ADXL345
datasheet, IEEE 754-2008, Microchip documentation, Patterson & Hennessy) before inclusion, and
every worked numerical example was recomputed by hand.

---

## Author

**Md. Nahidur Rahman Khan Nishat**
ID: 242-16-061 · Batch 20(B) · Department of CIS, Daffodil International University

Submitted to: **Md. Safayat Hossain**, Lecturer, Department of CIS

---

## Academic Integrity

This repository presents an academic case-study submission. All technical decisions, source
verification, and conclusions are the author's own, reviewed and approved prior to submission —
AI tools were used strictly as research, drafting, and formatting assistants, as disclosed in
**Annex A** of the report. Please do not submit this work, or a derivative of it, as your own for
any course.

---

<div align="center">
<sub>WFT-Core32 · CIS131 · Daffodil International University · Summer 2026</sub>
</div>
