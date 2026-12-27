# RISC-V Instruction Encoding Worksheet

**Assignment:** MEDS Module 3 – Part 3: Instruction Encoding  
**Simulator Used:** RARS (RISC-V Assembler and Runtime Simulator)  
**Architecture:** RISC-V RV32I  
**Instruction Count:** 6 (one instruction from each format)

---

## 1. R-Type Instruction

**Instruction:**
```asm
add x5, x6, x7
```

**Step 1: Identify the instruction fields**

| Field | Value | Binary |
|---|---:|---|
| funct7 | 0 | `0000000` |
| rs2 | x7 = 7 | `00111` |
| rs1 | x6 = 6 | `00110` |
| funct3 | 0 | `000` |
| rd | x5 = 5 | `00101` |
| opcode | 51 | `0110011` |

**Step 2: Arrange fields according to R-type format**

```text
funct7  | rs2   | rs1   | funct3 | rd    | opcode
0000000 | 00111 | 00110 | 000    | 00101 | 0110011
```

**Step 3: Concatenate all binary fields**

```text
00000000011100110000001010110011
```

**Step 4: Convert binary into hexadecimal**

```text
0000 0000 0111 0011 0000 0010 1011 0011
   0    0    7    3    0    2    B    3
```

**Final Encoding:**

```text
0x007302B3
```

---

## 2. I-Type Instruction

**Instruction:**
```asm
addi x8, x9, 10
```

**Step 1: Identify the instruction fields**

| Field | Value | Binary |
|---|---:|---|
| Immediate | 10 | `000000001010` |
| rs1 | x9 = 9 | `01001` |
| funct3 | 0 | `000` |
| rd | x8 = 8 | `01000` |
| opcode | 19 | `0010011` |

**Step 2: Arrange fields according to I-type format**

```text
Immediate       | rs1   | funct3 | rd    | opcode
000000001010    | 01001 | 000    | 01000 | 0010011
```

**Step 3: Concatenate all binary fields**

```text
00000000101001001000010000010011
```

**Step 4: Convert binary into hexadecimal**

```text
0000 0000 1010 0100 1000 0100 0001 0011
   0    0    A    4    8    4    1    3
```

**Final Encoding:**

```text
0x00A48413
```

---

## 3. S-Type Instruction

**Instruction:**
```asm
sw x10, 12(x11)
```

**Step 1: Identify the instruction fields**

The immediate value is 12.

```text
12 = 000000001100 (12-bit binary)
```

Split the immediate into two parts:

```text
imm[11:5] = 0000000
imm[4:0]  = 01100
```

| Field | Value | Binary |
|---|---:|---|
| imm[11:5] | Upper immediate | `0000000` |
| rs2 | x10 = 10 | `01010` |
| rs1 | x11 = 11 | `01011` |
| funct3 | 2 | `010` |
| imm[4:0] | Lower immediate | `01100` |
| opcode | 35 | `0100011` |

**Step 2: Arrange fields according to S-type format**

```text
imm[11:5] | rs2   | rs1   | funct3 | imm[4:0] | opcode
0000000   | 01010 | 01011 | 010    | 01100    | 0100011
```

**Step 3: Concatenate all binary fields**

```text
00000000101001011010011000100011
```

**Step 4: Convert binary into hexadecimal**

```text
0000 0000 1010 0101 1010 0110 0010 0011
   0    0    A    5    A    6    2    3
```

**Final Encoding:**

```text
0x00A5A623
```

---

## 4. B-Type Instruction

**Instruction:**
```asm
beq x12, x13, 16
```

**Step 1: Identify the instruction fields**

The branch offset is +16.

```text
16 = 000000010000 (13-bit immediate representation)
```

For B-type encoding, the immediate is arranged as:

```text
imm[12]    = 0
imm[10:5]  = 000000
imm[4:1]   = 1000
imm[11]    = 0
```

Note: The lowest immediate bit, imm[0], is always zero because branch offsets are multiples of 2.

| Field | Value | Binary |
|---|---:|---|
| imm[12] | Immediate bit 12 | `0` |
| imm[10:5] | Immediate bits 10–5 | `000000` |
| rs2 | x13 = 13 | `01101` |
| rs1 | x12 = 12 | `01100` |
| funct3 | 0 | `000` |
| imm[4:1] | Immediate bits 4–1 | `1000` |
| imm[11] | Immediate bit 11 | `0` |
| opcode | 99 | `1100011` |

**Step 2: Arrange fields according to B-type format**

```text
imm[12] | imm[10:5] | rs2   | rs1   | funct3 | imm[4:1] | imm[11] | opcode
0       | 000000    | 01101 | 01100 | 000    | 1000     | 0       | 1100011
```

**Step 3: Concatenate all binary fields**

```text
00000000110101100000100001100011
```

**Step 4: Convert binary into hexadecimal**

```text
0000 0000 1101 0110 0000 1000 0110 0011
   0    0    D    6    0    8    6    3
```

**Final Encoding:**

```text
0x00D60863
```

---

## 5. U-Type Instruction

**Instruction:**
```asm
lui x14, 0x12345
```

**Step 1: Identify the instruction fields**

The immediate value is:

```text
0x12345
```

Convert it into 20-bit binary:

```text
0001 0010 0011 0100 0101
```

Remove the spaces:

```text
00010010001101000101
```

| Field | Value | Binary |
|---|---:|---|
| Immediate [31:12] | `0x12345` | `00010010001101000101` |
| rd | x14 = 14 | `01110` |
| opcode | 55 | `0110111` |

**Step 2: Arrange fields according to U-type format**

```text
Immediate [31:12]   | rd    | opcode
00010010001101000101 | 01110 | 0110111
```

**Step 3: Concatenate all binary fields**

```text
00010010001101000101011100110111
```

**Step 4: Convert binary into hexadecimal**

```text
0001 0010 0011 0100 0101 0111 0011 0111
   1    2    3    4    5    7    3    7
```

**Final Encoding:**

```text
0x12345737
```

---

## 6. J-Type Instruction

**Instruction:**
```asm
jal x15, 32
```

**Step 1: Identify the instruction fields**

The jump offset is +32.

```text
32 = 0000000000100000 (binary)
```

For J-type encoding, the immediate is arranged as:

```text
imm[20]    = 0
imm[10:1]  = 0000010000
imm[11]    = 0
imm[19:12] = 00000000
```

| Field | Value | Binary |
|---|---:|---|
| imm[20] | Immediate bit 20 | `0` |
| imm[10:1] | Immediate bits 10–1 | `0000010000` |
| imm[11] | Immediate bit 11 | `0` |
| imm[19:12] | Immediate bits 19–12 | `00000000` |
| rd | x15 = 15 | `01111` |
| opcode | 111 | `1101111` |

**Step 2: Arrange fields according to J-type format**

```text
imm[20] | imm[10:1] | imm[11] | imm[19:12] | rd    | opcode
0       | 0000010000| 0       | 00000000   | 01111 | 1101111
```

**Step 3: Concatenate all binary fields**

```text
00000010000000000000011111101111
```

**Step 4: Convert binary into hexadecimal**

```text
0000 0010 0000 0000 0000 0111 1110 1111
   0    2    0    0    0    7    E    F
```

**Final Encoding:**

```text
0x020007EF
```

---

## 7. Final Encoding Verification

The six hand-calculated instruction encodings were loaded into the `.word` array in `part3_encoding.s` and tested using RARS.

| No. | Format | Instruction | Final Hex Encoding |
|---:|---|---|---|
| 1 | R-Type | `add x5, x6, x7` | `0x007302B3` |
| 2 | I-Type | `addi x8, x9, 10` | `0x00A48413` |
| 3 | S-Type | `sw x10, 12(x11)` | `0x00A5A623` |
| 4 | B-Type | `beq x12, x13, 16` | `0x00D60863` |
| 5 | U-Type | `lui x14, 0x12345` | `0x12345737` |
| 6 | J-Type | `jal x15, 32` | `0x020007EF` |

**Verification Result:** All six encodings were tested through the instruction-field extraction program in RARS.

**Conclusion:** The six instructions were manually encoded according to the RV32I instruction formats. Their hexadecimal values were then used in the RARS program to extract and display the opcode, rd, rs1, and funct3 fields.