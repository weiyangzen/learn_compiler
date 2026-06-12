# Research: sources/valgrind/VEX/pub/libvex_trc_values.h

## Purpose

`libvex_trc_values.h` defines magic dispatcher return-code values that VEX can place in the guest-state pointer slot when returning from translated code. These values tell the Valgrind dispatcher why execution stopped and what action is required before continuing.

## Important APIs and Data Structures

- `VEX_TRC_JMP_INVALICACHE` and `VEX_TRC_JMP_FLUSHDCACHE` request cache management before continuing.
- Signal exit values include `VEX_TRC_JMP_SIGTRAP`, `SIGSEGV`, `SIGBUS`, `SIGFPE`, `SIGFPE_INTDIV`, `SIGFPE_INTOVF`, and `SIGILL`.
- Emulation/control exits include `VEX_TRC_JMP_EMWARN`, `EMFAIL`, `CLIENTREQ`, `YIELD`, `NODECODE`, `MAPFAIL`, `NOREDIR`, `BORING`, and `EXTENSION`.
- Syscall exits distinguish `syscall`, several x86 `int` vectors, and `sysenter`.

## Control Flow

Translated code normally returns with the guest-state pointer still pointing at the thread's guest state. For exceptional exits, it returns one of these constants instead. The dispatcher inspects the value and performs the matching action: signal delivery, syscall handling, cache invalidation, scheduler yield, extension invocation, or normal continuation.

## Dependencies

The header uses only preprocessor constants because it can be included by assembly. Values are chosen to avoid Valgrind `VG_TRC_` values, which comments indicate are 60 or below.

## Integration Points

These constants bridge VEX-generated code and Valgrind core dispatch. They correspond conceptually to `IRJumpKind` values in `libvex_ir.h` and to dispatcher cases that handle guest events.

## Risks

The numeric values are ABI-like. Reusing or renumbering them without synchronizing dispatcher code can make translated code request the wrong action. New values should preserve the no-conflict rule with core Valgrind trace codes and remain representable in assembler contexts.

## Test and Build Signals

Signals include assembler/C builds, correct dispatch for guest syscalls and signals, regression tests for undecodable instructions and mapping failures, and cache-management tests for self-modifying code paths.
