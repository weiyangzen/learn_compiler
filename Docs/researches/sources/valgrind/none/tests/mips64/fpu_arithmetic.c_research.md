# Research: sources/valgrind/none/tests/mips64/fpu_arithmetic.c

## Purpose
This file is a Valgrind `none/tests` exerciser for MIPS64 floating-point arithmetic instructions. It drives single- and double-precision arithmetic, reciprocal, reciprocal-square-root, square-root, negation, absolute-value, and pre-r6 fused multiply/add-subtract style instructions through inline assembly macros from `macro_fpu.h`.

## Important APIs/data structures
The central function is `arithmeticOperations(flt_art_op_t op)`, compiled only when `__mips_hard_float` is defined. It consumes `flt_art_op_t`, `flt_art_op_names`, and operand arrays such as `fs_f`, `ft_f`, `fr_f`, `fs_d`, `ft_d`, and `fr_d` supplied by the macro/data layer. The emitted instruction work is delegated to `UNOPff`, `UNOPdd`, `BINOPf`, `BINOPd`, `TRIOPf`, and `TRIOPd`.

## Control flow
`main()` prints a banner and iterates over all supported `flt_art_op_t` values. The endpoint is ISA-dependent: r6 stops at `RSQRTD`, while older revisions include `MSUB*`, `MADD*`, `NMADD*`, and `NMSUB*`. For each operation, `arithmeticOperations()` iterates over all rounding modes from `TO_NEAREST` through `TO_MINUS_INFINITY`, sets the rounding mode, then iterates over `MAX_ARR` operands. A `switch` selects the inline-assembly macro and prints the operation name, result, and inputs. Division, multiplication, square-root, reciprocal, reciprocal-square-root, and fused operations round the printed result with `roundf()` or `round()` for stable expected-output comparison.

## Dependencies
The file includes `stdio.h`, `math.h`, `rounding_mode.h`, and `macro_fpu.h`. Within the listed files, `macro_fpu.h` supplies the operation enum, names, operand arrays via `const.h`, and the inline-assembly macros. `rounding_mode.h` is referenced but not part of this work item, so only its visible API use is relevant: `set_rounding_mode()`, `round_mode_t`, and `round_mode_name`.

## Integration points
This test integrates with Valgrind by printing deterministic instruction/result traces consumed by matching `.stdout.exp` files. It is tightly coupled to the MIPS compiler's inline assembly syntax and to preprocessor symbols describing hard-float and ISA revision support.

## Risks
Coverage disappears completely on soft-float builds. Several operations rely on rounded display values rather than exact floating-point bit patterns, so output stability depends on the host C library formatting and math functions. `RSQRT*` cases skip negative inputs, so negative-domain exception behavior is not tested here. The `NMSUBD` format string contains `0x%lf`, which is an unusual floating-point presentation and may be intentional expected-output legacy rather than a clean numeric format.

## Test/build signals
A useful build signal is whether this compiles under MIPS64 hard-float for both r6 and pre-r6 targets. Runtime success is the full printed trace matching the architecture-specific expected stdout for `fpu_arithmetic`, including the absence of fused-operation sections on r6.
