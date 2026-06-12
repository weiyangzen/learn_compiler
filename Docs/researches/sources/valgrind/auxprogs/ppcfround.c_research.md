# Research: sources/valgrind/auxprogs/ppcfround.c

## Purpose
`ppcfround.c` exercises many PowerPC floating-point instructions under all four FPSCR rounding modes. It prints bit-level results for use as reference data when validating VEX's PowerPC floating-point emulation.

## Important APIs/Data Structures
- `Result` stores the floating result plus condition register and FPSCR snapshots.
- `set_NEAREST()`, `set_ZERO()`, `set_PosINF()`, and `set_NegINF()` manipulate FPSCR rounding bits.
- `INSN(name, insn)` generates wrappers that load inputs into FPRs, execute an instruction, store the result, read FPSCR, and read CR.
- `double_as_ULong()`, `round_with_mask()`, and `showResult()` normalize printed bit patterns.
- `do_N_unary()`, `do_N_binary()`, and `do_N_ternary()` run generated wrappers over argument grids.

## Control Flow
`main()` allocates two argument arrays: broad floating values for unary/binary operations and a smaller multiply-add set. It invokes generated wrappers for move, negate, absolute value, add/sub/mul/div, integer conversion, fused multiply-add/subtract variants, reciprocal estimate, reciprocal square-root estimate, rounding-to-single, and select operations. Each test repeats under nearest, zero, positive-infinity, and negative-infinity rounding.

## Dependencies
It depends on PowerPC floating-point inline assembly, `malloc`, `assert`, and `stdio`. The instruction list assumes assembler support for classic PPC FPU mnemonics and record-form variants.

## Integration Points
This auxprog feeds manual or scripted comparison against Valgrind/VEX PPC instruction behavior. The record-form instructions help validate condition code side effects, although current printed output masks CR/FPSCR details.

## Risks
- The program is not portable beyond PPC-capable build/run environments.
- Some instructions are commented out, so coverage is broad but not complete.
- `showResult()` masks or rounds selected low bits for estimate instructions, which trades exactness for stable comparison.
- `malloc()` results are not checked before use.

## Test/Build Signals
Reference signals are successful native PPC compilation and stable output under each rounding mode. VEX validation compares native and Valgrind output for the same binary, allowing for the deliberate hide masks.
