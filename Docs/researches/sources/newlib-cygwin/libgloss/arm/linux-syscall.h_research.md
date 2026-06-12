# Research: sources/newlib-cygwin/libgloss/arm/linux-syscall.h

## Purpose
This header defines ARM Linux syscall numbers and socket subcall numbers used by the ARM Linux libgloss syscall assembly wrappers.

## Important APIs/Data Structures
The key macro base is `SYS_BASE`, set to `0x900000`. The header maps many `SYS_*` names to `SYS_BASE + number`, including file, process, signal, networking, time, and newer 32/64-bit variants. It also defines socketcall operation numbers such as `SYS_SOCKET`, `SYS_BIND`, `SYS_CONNECT`, `SYS_SEND`, and `SYS_RECVMSG`.

## Control Flow
There is no runtime control flow. The preprocessor constants are consumed by assembly macros that emit `swi #SYS_name` instructions.

## Dependencies
This file is self-contained and intended for assembler inclusion. It intentionally avoids C-only constructs.

## Integration Points
`linux-syscalls0.S` includes it to generate syscall stubs. The numeric values must match the ARM Linux EABI/OABI interface expected by the execution environment used by this old libgloss port.

## Risks
Syscall number drift or ABI mismatch is the main risk. These constants represent a fixed historical ARM Linux syscall table; using them against a different ABI, emulator mode, or kernel interface can produce wrong syscalls.

## Test/Build Signals
Assembly build of `linux-syscalls0.S` is the primary compile signal. Runtime syscall smoke tests for `read`, `write`, `open`, `brk`, and socket wrappers validate that the table matches the target kernel/emulator.
