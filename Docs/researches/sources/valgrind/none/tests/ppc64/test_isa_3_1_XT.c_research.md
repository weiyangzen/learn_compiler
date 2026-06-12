# Research: sources/valgrind/none/tests/ppc64/test_isa_3_1_XT.c

## Purpose
Tests ISA 3.1 instructions centered on VSX/XT register results and VSX memory operations. It covers VSX pair loads/stores, prefixed floating-point and VSX load/store forms, endian-aware reverse load/store forms, immediate splat/load-constant operations, bfloat16 conversion, blend/permutation/evaluation operations, and per-element mask generation.

## Important APIs/Data Structures
- Numerous `test_*` inline-assembly wrappers encode individual displacement, immediate, index, and mnemonic variants.
- `testgroup_generic` organizes instruction families including `lxvkq`, `lxvp/stxvp`, `lxvr*/stxvr*`, `plfd/plfs/plx*`, `pst*`, `xvcv*bf16*`, `xxblendv*`, `xxeval`, `xxgenpcv*`, `xxpermx`, `xxsplti32dx`, `xxspltidp`, and `xxspltiw`.
- Optional table masks drive special printing for DP/SP and bfloat16 lanes.
- `vec_xs`, `vec_xt`, `current_test`, `current_cr`, and `current_fpscr` connect the file-local wrappers to common harness state.

## Control Flow
`main` parses the standard ISA 3.1 options and builds shared input tables. `do_tests` walks `testgroup_generic` and calls `testfunction_generic`. The generic loop parses the operand form, initializes buffers and registers, iterates selected argument combinations, prints the instruction header, optionally executes the wrapper under `setjmp` recovery, and prints XT/XS/FPR/vector/buffer outputs chosen by the form parser.

## Dependencies
- Requires `HAS_ISA_3_1`; otherwise the fallback `main` prints `NO ISA 3.1 SUPPORT`.
- Uses `isa_3_1_helpers.h` and `test_isa_3_1_common.c` for VSX register variables, buffer setup, iterator tables, bfloat16/SP/DP formatting, and prefix/load-store classification.
- Requires AltiVec/VSX compiler support and an assembler that recognizes ISA 3.1 VSX, prefixed, and bfloat16 mnemonics.
- Uses POSIX signal APIs and C runtime allocation/string/CLI facilities.

## Integration Points
- Shares expected-output conventions and command-line controls with the other ISA 3.1 test executables.
- Memory instructions integrate with the common result buffer to expose changed bytes/words, which is critical for store width and endian regressions.
- Immediate families reduce runtime iteration by encoding representative immediates directly as separate wrappers and table rows.

## Risks
- This file has a very large instruction table; expected-output updates are easy to desynchronize from wrapper order or formatting.
- Some operations produce undefined lanes or special floating values, making output masks and helper printing policy part of the test semantics.
- Store/load tests depend on buffer alignment, endian interpretation, and correct detection of `uses_load_buffer`/`uses_store_buffer` in common code.
- Assembler support for bfloat16 and newer VSX mnemonics can lag behind source availability.

## Test/Build Signals
- Supported runs produce per-instruction output and finish with `All done. Tested ... different instruction groups`.
- Unsupported builds print `NO ISA 3.1 SUPPORT`.
- Sibling `.vgtest` and expected-output files are the authoritative regression signal.
