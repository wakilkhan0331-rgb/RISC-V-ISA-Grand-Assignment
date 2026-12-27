# RISC-V Privileged Architecture Summary

## 1. Introduction

The RISC-V Privileged Architecture defines how a processor manages system-level operations, memory protection, interrupts, and exceptions. It provides different privilege levels to control access to hardware and system resources. These levels help protect the operating system and applications from unauthorized operations.

## 2. Privilege Levels

RISC-V defines three main privilege levels:

- **Machine Mode (M-mode):** This is the highest privilege level. It provides access to hardware resources and system-level control. The processor normally starts execution in M-mode after reset.
- **Supervisor Mode (S-mode):** This mode is mainly used by operating systems. It manages operating-system services, memory management, and application execution.
- **User Mode (U-mode):** This is the least privileged mode. Normal application programs execute in this mode and have restricted access to system resources.

These privilege levels provide protection by preventing user applications from directly performing restricted system operations.

## 3. Control and Status Registers (CSRs)

Control and Status Registers (CSRs) store information about processor status, configuration, interrupts, and exceptions. Important machine-level CSRs include:

| CSR | Purpose |
|---|---|
| `mstatus` | Stores processor status, privilege information, and interrupt-enable states. |
| `misa` | Reports the supported RISC-V ISA and extensions. |
| `mtvec` | Stores the base address and mode of the machine trap handler. |
| `mepc` | Stores the address of the instruction that was interrupted or caused an exception. |
| `mcause` | Identifies the cause of an interrupt or exception. |
| `mtval` | Provides additional information about certain exceptions, such as a faulting address. |
| `mie` | Contains interrupt-enable bits. |
| `mip` | Indicates pending interrupts. |
| `medeleg` | Controls delegation of supported exceptions to Supervisor mode. |
| `mideleg` | Controls delegation of supported interrupts to Supervisor mode. |

Supervisor mode also has corresponding CSRs, such as `sstatus`, `stvec`, `sepc`, and `scause`.

## 4. Trap Handling

A trap is an event that transfers processor control to a trap handler. Traps include synchronous exceptions and asynchronous interrupts.

Examples include:
- Illegal instruction execution.
- Invalid memory access.
- Breakpoint exceptions.
- Timer interrupts.
- External interrupts.

The general trap-handling process is:

1. An interrupt or exception occurs during program execution.
2. The processor determines the privilege level responsible for handling the trap. By default, traps are handled in Machine mode, but supported traps can be delegated to Supervisor mode using `medeleg` and `mideleg`.
3. The processor saves the address of the interrupted or faulting instruction in `mepc` (or `sepc` for Supervisor mode).
4. The cause of the trap is recorded in `mcause` (or `scause`).
5. Additional exception information may be stored in `mtval` (or `stval`).
6. The processor updates the interrupt and previous-privilege information in `mstatus`.
7. The processor transfers control to the trap handler address configured through `mtvec` (or `stvec`).

The trap handler identifies the event, performs the required operation, and prepares the processor to resume execution.

## 5. Trap Return

After handling a trap, the processor uses a special return instruction to resume execution.

- `MRET` returns from a Machine-mode trap.
- `SRET` returns from a Supervisor-mode trap.

These instructions restore the previous privilege and interrupt-enable states using the saved information in the status register. They also restore the program counter from `mepc` or `sepc`, allowing execution to continue from the saved instruction address.

## 6. Conclusion

The RISC-V Privileged Architecture provides a structured mechanism for managing processor privilege levels, system resources, interrupts, and exceptions. Machine, Supervisor, and User modes provide different levels of access and protection. CSRs maintain the processor's control and status information, while trap-handling mechanisms allow the processor to respond to exceptional events and safely resume execution.

**Reference:** RISC-V Instruction Set Manual, Volume II: Privileged Architecture, Sections 3.1–3.4.