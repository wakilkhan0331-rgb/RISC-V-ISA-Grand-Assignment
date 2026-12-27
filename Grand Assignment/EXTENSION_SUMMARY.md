# RISC-V C Extension (Compressed Instructions) Summary

## 1. Introduction

The RISC-V C extension, also known as the Compressed Instruction Extension (RVC), reduces program size by providing 16-bit encodings for commonly used instructions. In the base RISC-V ISA, instructions are normally 32 bits long. The C extension allows 16-bit and 32-bit instructions to be used together in the same program.

Its main purpose is to improve code density and reduce memory requirements, especially in embedded systems.

## 2. Main Features

- Provides shorter 16-bit encodings for commonly used instructions.
- Reduces program memory requirements.
- Allows compressed and standard 32-bit instructions to be mixed.
- Uses restricted register fields and smaller immediate values to achieve shorter instruction encodings.
- Can reduce program code size by approximately 25–30% in typical applications.

## 3. Important Instructions

Some commonly used instructions provided by the C extension include:

| Instruction | Function |
|---|---|
| `C.ADDI` | Adds an immediate value to a register. |
| `C.LI` | Loads an immediate value into a register. |
| `C.LW` | Loads a 32-bit word from memory. |
| `C.SW` | Stores a 32-bit word into memory. |
| `C.J` | Performs an unconditional jump. |
| `C.BEQZ` | Branches if a register contains zero. |
| `C.BNEZ` | Branches if a register is not zero. |

These compressed instructions represent equivalent operations from the base RISC-V instruction set.

## 4. Applications

The C extension is particularly useful in:

- Embedded systems with limited program memory.
- Microcontrollers and low-power devices.
- Memory-constrained computing systems.
- Applications where reducing instruction memory traffic is important.

By reducing the size of executable programs, the C extension helps improve memory utilization and can reduce instruction-fetch bandwidth requirements.

## 5. Conclusion

The RISC-V C extension improves code density by introducing 16-bit compressed instruction formats alongside standard 32-bit instructions. It reduces program size while maintaining compatibility with the base RISC-V instruction set. This makes it useful for embedded systems and other applications with limited memory resources.

**Reference:** RISC-V Unprivileged Architecture Specification, Chapter 27.1 – "C" Extension for Compressed Instructions, Version 2.0.