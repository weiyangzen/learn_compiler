# Research: sources/valgrind/auxprogs/ppc64shifts.c

## Purpose
`ppc64shifts.c` is a PowerPC diagnostic generator that executes shift instructions directly and prints result/XER carry behavior for many operands and shift counts. It provides ground-truth output for validating Valgrind/VEX PowerPC shift emulation.

## Important APIs/Data Structures
- `ULong` is the 64-bit operand/result type.
- `INSN_SRADI(n)` and `INSN_SRAWI(n)` generate one wrapper function for each immediate shift count.
- `all_sradi[64]` and `all_srawi[32]` index immediate-shift wrappers.
- Binary wrappers include `do_srad`, `do_sraw`, `do_srd`, `do_srw`, `do_sld`, and `do_slw`.
- `args64` is a curated set of zero, sign-boundary, high-word, low-word, and all-ones test operands.

## Control Flow
Immediate wrappers execute inline assembly for fixed shift amounts and read XER via `mfxer`. Binary wrappers execute register-count shift instructions. `do_unary()` iterates immediate shift functions across all operands; `do_binary()` iterates counts from 0 through 73 across all operands. `main()` runs every shift family and prints normalized text lines containing result and XER CA bit.

## Dependencies
It depends on a PowerPC compiler and CPU/assembler supporting the listed instructions and GCC-style inline assembly constraints. It uses only libc `stdio` otherwise.

## Integration Points
The generated output is useful when updating VEX guest PPC instruction semantics or regression expectations. It is an auxprog, not part of Cachegrind or core runtime.

## Risks
- The source is architecture-specific and will not compile on non-PowerPC targets.
- Inline assembly register constraints and XER behavior are compiler/ABI sensitive.
- The duplicated operand list intentionally includes repeated boundary values; simplifying it could reduce coverage.
- Output volume is large enough that consumers should redirect to files.

## Test/Build Signals
Build with a PPC-capable compiler and run natively to produce reference output. The key validation signal is stable printed results and carry bits across native hardware and Valgrind/VEX execution for the same binary.
