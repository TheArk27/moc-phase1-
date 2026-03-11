# MOS Phase 1 — Multiprogramming Operating System
## Virtual Machine Implementation in C++

---

## 1. Project Overview

This project implements a single-program batch Virtual Machine (VM) simulating
an Operating System. It runs jobs sequentially from an input file and writes
results to an output file, mimicking a card-reader / line-printer environment.

---

## 2. Architecture

### Memory Layout
```
+-------+-------+     +-------+
| M[00] | M[01] | ... | M[99] |    100 words × 4 bytes each
+-------+-------+     +-------+
  Page 0 (words 0–9)
  Page 1 (words 10–19)   ← typical data area for GD/PD
  ...
  Page 9 (words 90–99)
```
Initialised with `'*'` (NOT '0' per spec).

### CPU Registers

| Register | Size   | Purpose                            |
|----------|--------|------------------------------------|
| R        | 4 bytes| General-purpose register           |
| IR       | 4 bytes| Instruction Register               |
| IC       | int    | Instruction Counter (0–99)         |
| C        | bool   | Condition Toggle (for CR/BT)       |
| SI       | int    | Service Interrupt (1=GD, 2=PD, 3=H)|

---

## 3. Instruction Set

Each instruction occupies exactly **one word (4 bytes)**:

```
[OP1][OP2][ADDR_TENS][ADDR_UNITS]
```

| Opcode | Mnemonic | Operation                                  |
|--------|----------|--------------------------------------------|
| `GD`   | Get Data | Read a data card into M[addr..addr+9]       |
| `PD`   | Print Data| Print M[addr..addr+9] to output file       |
| `LR`   | Load Reg | R ← M[addr]                                |
| `SR`   | Store Reg| M[addr] ← R                                |
| `CR`   | Compare  | C ← (R == M[addr])                         |
| `BT`   | Branch T | if C then IC ← addr                        |
| `H`    | Halt     | SI = 3 → terminate job                     |

---

## 4. Execution Modes

```
MASTER MODE (OS)          SLAVE MODE (User Program)
────────────────          ──────────────────────────
LOAD()                    EXECUTEUSERPROGRAM()
  ├─ Read $AMJ              ├─ FETCH: IR ← M[IC]
  ├─ Load program cards     ├─ IC++
  └─ On $DTA:               ├─ DECODE opcode
       STARTEXECUTION()     └─ EXECUTE instruction
                                ├─ GD/PD/H → SI, call MOS_HANDLER
                                └─ LR/SR/CR/BT → execute directly
```

---

## 5. Input File Format

```
$AMJ[JobID(4)][TimeLimit(4)][LineLimit(4)]
[Program Card 1 — up to 10 instructions packed as 40 chars]
[Program Card 2 — optional additional cards]
$DTA
[Data Card 1 — 40-char string read by GD instructions]
[Data Card 2 — ...]
$END
```

### Control Cards

| Card    | Action                                              |
|---------|-----------------------------------------------------|
| `$AMJ`  | Start of job — reset memory/registers               |
| `$DTA`  | Start execution — call STARTEXECUTION()             |
| `$END`  | End of job — write two blank lines, load next job   |

---

## 6. How to Build & Run

```bash
# Compile
g++ -std=c++17 -Wall -o mos mos_v2.cpp

# Run
./mos input.txt output.txt
```

---

## 7. Test Jobs Summary

| Job | Tests                                     | Expected Output                  |
|-----|-------------------------------------------|----------------------------------|
| 1   | `GD` + `PD` (basic I/O)                  | Prints data card                 |
| 2   | `CR` + `BT` with matching strings        | Prints string (match detected)   |
| 3   | `GD` + `LR` + `SR` + `PD` (copy)        | Prints copied data               |
| 4   | Multiple `GD`/`PD` pairs (multi-print)   | Prints two lines                 |
| 5   | `CR` + `BT` with matching strings        | Prints matched string            |
| 6   | `CR` + `BT` with NON-matching strings    | Halts silently (no print)        |
| 7   | Triple `GD`/`PD` sequence               | Prints three lines               |

---

## 8. Memory Addressing Example (Job 2)

```
Memory after loading:
  Word 00: [GD10]   ← fetch data card → M[10..19]
  Word 01: [GD20]   ← fetch data card → M[20..29]
  Word 02: [LR10]   ← R = M[10]
  Word 03: [CR20]   ← C = (R == M[20])
  Word 04: [BT06]   ← if C, jump to word 6
  Word 05: [H   ]   ← halt (if strings differ)
  Word 06: [PD10]   ← print M[10..19]
  Word 07: [H   ]   ← halt (after print)
```

---

## 9. Key Design Decisions (per spec)

- **Init with `'*'`**: All memory and registers start with `'*'`, never `'0'`
- **SI mechanism**: GD/PD/H set `SI` and call `MOS_HANDLER()` — mode switch
- **`$END`**: Writes two blank lines to separate job output blocks
- **Overflow guard**: If `memPtr >= 100`, job is aborted and input is flushed
- **Line limit**: `PD` enforces `lineLimit`; exceeding it triggers `SI=3`

---

*MOS Phase 1 — Foundation for Phase 2 (error handling) and Phase 3 (multiprogramming)*
