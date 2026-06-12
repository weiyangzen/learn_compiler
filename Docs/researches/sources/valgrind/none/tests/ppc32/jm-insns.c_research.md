# Research: sources/valgrind/none/tests/ppc32/jm-insns.c

## Purpose

`jm-insns.c` is a broad PowerPC instruction exercise harness used by Valgrind's `none/tests/ppc32` area. It runs many small inline-assembly instruction wrappers over generated integer, floating-point, and optional AltiVec argument sets, then prints destination register values plus relevant CR/XER/FPSCR/VSCR state. The file is designed as a conformance-style output generator for PPC instruction decoding and execution, including immediate-field patching for instructions whose immediate operands are varied at runtime.

## Important APIs and Data Structures

- `test_func_t` is a no-argument instruction-wrapper function pointer. Each wrapper writes or reads fixed global register variables such as `r14` through `r17` or `f14` through `f17`.
- `test_t` pairs a wrapper function with the printed instruction name.
- `test_table_t` groups a `test_t` array, a human-readable group description, and a packed flag word.
- `enum test_flags` partitions the flag word into argument shape (`PPC_ONE_ARG`, `PPC_TWO_I16`, `PPC_LD_ARGS`, etc.), instruction type (`PPC_ARITH`, `PPC_LOGICAL`, `PPC_COMPARE`, `PPC_LDST`, etc.), instruction family (`PPC_INTEGER`, `PPC_FLOAT`, `PPC_ALTIVEC`, `PPC_FALTIVEC`, `PPC_MISC`, etc.), and side-effect bits (`PPC_CR`, `PPC_XER_CA`).
- `insn_sel_flags_t` stores command-line selection state for argument counts, instruction types, families, and CR-updating variants.
- Global argument tables include `iargs`, `ii16`, `fargs`, and, when `HAS_ALTIVEC` is defined, `viargs` and `vfargs`.
- Fixed register variables bind C names to PPC registers: `r14`-`r17` and `f14`-`f17`; AltiVec paths use vector variables and memory buffers.

## Control Flow

The file declares many `test_*` wrappers, each consisting primarily of one PPC instruction and a return. These wrappers are listed in many `tests_*` arrays, and those arrays are collected by `all_tests`.

`main` parses either the simple option set enabled by `USAGE_SIMPLE` or the fuller option set in the disabled branch. It then builds the selected argument tables, optionally builds AltiVec argument tables, prints verbose selection details, and calls `do_tests`.

`do_tests` iterates `all_tests`, filters each group by argument count, instruction type, family, and CR-update requirement, selects the matching loop table for that family, and invokes the selected loop for each matching instruction wrapper. Integer, floating-point, load/store, special-form, and AltiVec loops set source registers, clear or seed status registers, execute the wrapper, capture result/status state, and print a canonical line.

Immediate-form tests use `init_function` to copy a two-instruction wrapper into a stack buffer, patch specific immediate bit fields with `_patch_op_imm`, flush/invalidate the instruction cache via `invalidate_icache`, and execute the patched copy.

## Dependencies

- Standard C and compiler support for GCC-style global register variables and inline assembly.
- PPC assembler support for the tested instructions and register names.
- `tests/sys_mman.h`, `tests/malloc.h`, `config.h`, and local `opcodes.h`.
- Preprocessor feature gates: `NO_FLOAT`, `HAS_ALTIVEC`, `IS_PPC405`, `__powerpc64__`, and ABI details such as `_CALL_ELF`.
- `opcodes.h` supplies hand-assembled `dcbt`/`dcbtst` forms used by miscellaneous data-cache tests.

## Integration Points

This file integrates with Valgrind's PPC test suite as a standalone executable whose stdout is compared against expected output. It is also sensitive to build configuration: enabling AltiVec, disabling floating point, or targeting PPC405 changes the instruction groups that exist. The generated output exercises Valgrind/VEX instruction semantics rather than a library API.

## Risks

- The harness intentionally mutates code buffers and depends on correct instruction cache invalidation; missing or wrong cache management can execute stale instruction encodings.
- Global register variables and inline assembly clobbers are fragile. The file comments explicitly note register convention hazards and require `_patch_op_imm` to remain inline.
- Output is architecture-, assembler-, and ABI-sensitive. PPC64 paths, ELFv1 function descriptors, and optional instruction-family macros all change behavior.
- Floating-point NaN, denormal, and FPSCR behavior can vary; the harness limits some cases and comments that FPSCR testing is incomplete.
- Some operation results, such as division by zero or undefined bits from special registers, are skipped or treated carefully because hardware behavior can be implementation-defined.

## Test and Build Signals

Build comments recommend GCC with `-Winline -Wall -g -O -mregnames -maltivec`, plus `-m64` for 64-bit builds. Successful execution prints instruction group headings, per-instruction input/result/status lines, and a final `All done. Tested ... different instructions` summary. Useful selection signals include options for integer arithmetic (`-i`), integer logical (`-l`), compare (`-c`), load/store (`-L`), floating point (`-f`), AltiVec (`-a`), miscellaneous (`-m`), shift algebraic (`-s`), mfspr (`-M`), all (`-A`), and verbose mode (`-v`).
