# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/cpuid.h

## Purpose

`cpuid.h` provides inline x86-64 helpers for executing the `cpuid` instruction and testing whether a CPU flags register bit can be changed.

## Important APIs/Data Structures

- `cpuid(uint32_t *a, uint32_t *b, uint32_t *c, uint32_t *d, uint32_t ain, uint32_t cin = 0)` executes `cpuid`.
- `can_set_flag(uint32_t long flag)` toggles an EFLAGS/RFLAGS bit and reports whether the change stuck.

## Control Flow

`cpuid()` loads EAX and ECX inputs, executes the instruction, and stores EAX/EBX/ECX/EDX outputs. `can_set_flag()` saves RFLAGS, writes a toggled copy, reads flags again, restores the original flags, and compares changed bits.

## Dependencies

The header depends on GCC-style inline assembly, `uint32_t`, `bool`, and x86-64 compilation. Non-x86-64 targets hit a preprocessor error.

## Integration Points

Cygwin CPU feature detection and low-level initialization code can include this header to query hardware capabilities without external assembly files.

## Risks

This header is architecture-specific and intentionally fails on unsupported targets. Inline assembly constraints must preserve ABI expectations, especially around RBX in position-independent code. Callers must pass valid output pointers.

## Test/Build Signals

Build should succeed on x86-64 and fail loudly elsewhere. Runtime tests should compare known CPUID vendor/feature leaves with compiler intrinsics or OS-reported capabilities and verify `can_set_flag()` for safe flag bits.
