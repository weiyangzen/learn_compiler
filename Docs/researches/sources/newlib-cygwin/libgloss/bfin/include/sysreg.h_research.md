# Research: sources/newlib-cygwin/libgloss/bfin/include/sysreg.h

## Purpose

`sysreg.h` defines symbolic register identifiers for Blackfin `sysreg_read` and `sysreg_write` operations. It also enforces, when available, the compiler version expected by this include file.

## Important APIs/Data Structures

- A compiler-version guard checks `__VERSIONNUM__` and errors unless it equals `0x08000801`.
- The anonymous enum lists word-sized system register identifiers: index registers `I0`-`I3`, modify registers `M0`-`M3`, base registers `B0`-`B3`, length registers `L0`-`L3`, loop registers, return registers, `SEQSTAT`, `SYSCFG`, cycle counters, accumulators, `FP`, `SP`, and `ASTAT`.
- The enum then lists double-word identifiers `reg_A0` and `reg_A1`, followed by `__num_SysRegs`.
- `STACKPOINTER` aliases `reg_SP`; `FRAMEPOINTER` aliases `reg_FP`.

## Control Flow

All behavior is compile-time. If `__VERSIONNUM__` is defined and does not match the expected value, preprocessing stops with an error. Include guards and optional MISRA diagnostics wrap the enum definitions.

## Dependencies

The header depends on compiler builtins or library functions named by its comment, specifically `sysreg_read` and `sysreg_write`, to interpret these enum values. It depends on compiler macro `__VERSIONNUM__` for compatibility checking and on `_MISRA_RULES`/`__NO_BUILTIN` for diagnostics/system-header handling.

## Integration Points

Compiler intrinsics, runtime code, debuggers, and low-level exception/interrupt support can use these enum constants instead of hard-coded register numbers. `STACKPOINTER` and `FRAMEPOINTER` provide conventional names for stack and frame register access.

## Risks

The explicit compiler-version check means this header is tied to a specific compiler numbering scheme; newer or older compilers defining `__VERSIONNUM__` will fail even if otherwise compatible. Enum ordering is part of the implicit ABI with `sysreg_read`/`sysreg_write`, so reordering would break register access.

## Test/Build Signals

Build signals include a successful compile with the expected compiler version and an intentional error when `__VERSIONNUM__` differs. Compile tests should read or write representative word-sized and double-word registers through the corresponding sysreg builtins, and verify `STACKPOINTER`/`FRAMEPOINTER` aliases compile.
