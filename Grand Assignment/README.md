# RISC-V Assembly Programming – Grand Assignment

## Overview

This repository contains the Grand Assignment for **MEDS Module 3: RISC-V Instruction Set Architecture**.

The assignment covers three major areas of RISC-V assembly programming:

1. Array Processing using assembly functions.
2. Recursive Algorithm using Fibonacci with memoization.
3. Instruction Encoding and Decoding for all six RISC-V instruction formats.

All assembly programs were developed and tested using **RARS (RISC-V Assembler and Runtime Simulator)**.

## Project Location

```text
D:\M.Sc\Lab_work\Module_3\Grand Assignment
```

## Project Structure

```text
Grand Assignment/
│
├── array_ops
├── array_ops_output.PNG
│
├── recursion
├── recursion_output.PNG
│
├── encoding
├── encoding_output.PNG
│
├── ENCODING_WORKSHEET.md
│
├── README.md
│
├── PRIVILEGED_SUMMARY.md
└── EXTENSION_SUMMARY.md
```

*Note: Windows File Explorer may hide file extensions for some files. The source files are displayed using the names shown in the project folder.*

---

## Part 1: Array Processing

**Source File:** `array_ops`

**Output Screenshot:** `array_ops_output.PNG`

### Description

This program performs different operations on an array containing 12 signed integers, including positive and negative values.

The following functions are implemented:

- `sum_array`: Calculates the sum of all array elements.
- `find_min`: Finds the minimum element.
- `find_max`: Finds the maximum element.
- `count_negative`: Counts the negative elements.

Each function receives the array address and its size through the argument registers and returns its result in `a0`.

### Test Data

```text
[10, -5, 20, -15, 30, 8, -2, 40, -10, 25, 6, -4]
```

### Expected Output

```text
Sum: 103
Minimum: -15
Maximum: 40
Negative count: 5
```

### Result

All four array-processing functions executed successfully in RARS, producing the expected results.

---

## Part 2: Recursive Algorithm – Fibonacci with Memoization

**Source File:** `recursion`

**Output Screenshot:** `recursion_output.PNG`

### Description

This program implements the recursive Fibonacci algorithm using memoization.

The Fibonacci sequence is defined as:

```text
F(0) = 0
F(1) = 1
F(n) = F(n-1) + F(n-2)
```

Memoization stores previously calculated Fibonacci values in a cache array. This avoids unnecessary repeated calculations and improves execution efficiency.

The implementation uses genuine recursive function calls and follows the RISC-V calling convention.

### Test Cases

The program calculates:

- Fibonacci(10)
- Fibonacci(15)
- Fibonacci(20)

### Expected Output

```text
Fibonacci(10) = 55
Fibonacci(15) = 610
Fibonacci(20) = 6765
```

### Result

The recursive Fibonacci program executed successfully in RARS and produced all expected values.

---

## Part 3: RISC-V Instruction Encoding and Decoding

**Source File:** `encoding`

**Output Screenshot:** `encoding_output.PNG`

**Hand-Encoding Worksheet:** `ENCODING_WORKSHEET.md`

### Description

This part demonstrates manual encoding and program-based decoding of six RISC-V instructions.

One instruction was selected from each of the six instruction formats:

| Format | Instruction | Hexadecimal Encoding |
|---|---|---|
| R-Type | `add x5, x6, x7` | `0x007302B3` |
| I-Type | `addi x8, x9, 10` | `0x00A48413` |
| S-Type | `sw x10, 12(x11)` | `0x00A5A623` |
| B-Type | `beq x12, x13, 16` | `0x00D60863` |
| U-Type | `lui x14, 0x12345` | `0x12345737` |
| J-Type | `jal x15, 32` | `0x020007EF` |

### Decoding Implementation

The six hexadecimal instruction values are stored using `.word` directives.

The program uses bitwise operations, shifting, and masking to extract the following fields:

- Opcode
- Destination register (`rd`)
- First source register bit field (`rs1`)
- Function code (`funct3`)

**Note:** For S-type, B-type, U-type, and J-type instructions, some extracted bit fields represent immediate bits rather than actual register operands. The program displays the requested raw bit fields.

### Result

All six instruction encodings were tested using the decoding program in RARS. The extracted fields were checked against their corresponding instruction encodings.

The hand calculations and binary field arrangements are documented in `ENCODING_WORKSHEET.md`.

---

## Software and Tools

| Tool | Purpose |
|---|---|
| RARS | Assembly programming, execution, and debugging |
| RISC-V RV32I | Target instruction set architecture |
| Markdown | Assignment documentation |

## Execution Instructions

1. Open RARS.
2. Open the required assembly source file.
3. Assemble the program.
4. Run the program.
5. Check the console output against the expected results.
6. Refer to the corresponding output screenshot for execution evidence.

## Assignment Evidence

The following screenshots provide evidence of successful program execution:

| Screenshot | Description |
|---|---|
| `array_ops_output.PNG` | Part 1: Array processing results |
| `recursion_output.PNG` | Part 2: Recursive Fibonacci results |
| `encoding_output.PNG` | Part 3: Instruction field extraction |

## Conclusion

This assignment demonstrates practical implementation of RISC-V assembly programming concepts, including function calls, array manipulation, recursion, memoization, instruction formats, and bit-field extraction.

The three programming tasks were implemented and tested successfully using RARS. The accompanying screenshots and encoding worksheet provide supporting evidence and documentation of the work.