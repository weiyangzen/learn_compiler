# Research: sources/valgrind/none/tests/mips64/macro_fpu.h

## Purpose
This header is the shared FPU instruction test harness for MIPS64 Valgrind tests. It defines operation enums, human-readable operation names, and inline-assembly macros for floating-point arithmetic, conversion, compare, branch, and conditional-control tests.

## Important APIs/data structures
The key data types are `flt_art_op_t`, `flt_dir_op_t`, and `flt_round_op_t`, with corresponding name arrays `flt_art_op_names`, `flt_dir_op_names`, and `flt_round_op_names`. Arithmetic/conversion macros include `UNOPdd`, `UNOPff`, `UNOPfd`, `UNOPdf`, `UNOPfw`, `UNOPdw`, `UNOPwd`, `UNOPwf`, `UNOPld`, `UNOPdl`, `UNOPls`, `UNOPsl`, `BINOPf`, `BINOPd`, `TRIOPf`, and `TRIOPd`. Branch/condition macros include `TESTINST1s`, `TESTINST1d`, `TESTINST2s`, `TESTINST2d`, `TESTINST_CONDs`, and `TESTINST_CONDd`.

## Control flow
As a header, it has no standalone runtime flow. Its macros expand inside test drivers. The arithmetic macros execute one instruction, read FCSR with `cfc1 $31`, and leave the result in caller-owned variables such as `fd_f`, `fd_d`, `fd_w`, or `fd_l`. Conditional macros construct inline labels, set up FPU comparison state, execute branch or compare instructions, and print the resulting single- or double-precision output.

## Dependencies
The header includes `const.h`, which supplies operand arrays, integer fixtures, `MAX_ARR`, and related constants used by macro expansions. Most macro definitions are gated by `__mips_hard_float`; pre-r6 enum members and instruction forms are gated by `__mips_isa_rev < 6`.

## Integration points
The header is used directly by `fpu_arithmetic.c` and `fpu_branches.c` in this work item, and its conversion-related enums/macros are likely intended for sibling FPU tests. It centralizes instruction spelling and formatted trace output so multiple drivers can share a consistent oracle style.

## Risks
The macros assume caller-local variable names such as `i`, `fcsr`, `fd_d`, and `fd_f`, which makes them compact but fragile. The operation-name arrays list pre-r6 names unconditionally, while enum availability changes with ISA revision; current users avoid out-of-range access by choosing an ISA-dependent endpoint. Inline labels are generated from instruction strings and indices, so unusual instruction text can create invalid labels. FCSR is captured but not always printed by consumers.

## Test/build signals
The header is validated indirectly by successful builds and stdout matches of the FPU tests that include it. Build failures often point to missing hard-float support, unsupported pre-r6 instructions, or caller functions missing the variable names expected by macro expansion.
