# Research: sources/valgrind/none/tests/ppc64/test_isa_2_06_part2.c

## Purpose

This file is the second PowerPC/VSX ISA 2.06 test slice for Valgrind's PPC64 tests. Under `HAS_VSX`, it exercises VSX vector and scalar floating-point operations, vector comparisons, multiply-add/subtract forms, scalar division extensions, unsigned floating-point conversion instructions, `bpermd`, `xxsel`, `xxspltw`, and `stdbrx`. It also supports command-line filtering between scalar division tests and other instruction groups.

## Important APIs/Data Structures

- `Bool`, `True`, and `False` provide simple local boolean state for variant selection.
- Register-bound globals `r14`-`r17`, `f14`-`f17`, and vector globals `vec_out`, `vec_inA`, `vec_inB`, `vec_inC` are the operand/result transport layer for inline assembly.
- `div_flags` and `div_xer` capture condition register and XER state after integer division-extension instructions.
- `SCALAR_DIV_INST` and `OTHER_INST` are bitmask groups used by command-line selection.
- `fp_test_args_t` stores indexes into special floating-point argument tables.
- `build_special_fargs_table()` creates double and single special-value arrays (`spec_fargs`, `spec_sp_fargs`) covering finite values, zeros, infinities, NaNs, denormals, and extra conversion inputs.
- `vx_fp_test_t` classifies vector/scalar FP tests by precision and operation type.
- `simple_test_t` describes `fct*` conversion tests.
- `div_ext_test_t` describes division-extension opcode families, operand width, and OE variant status.
- `all_tests[]` maps category callbacks to human-readable section names and command-line group masks.

## Control Flow

`main()` parses `-d`, `-o`, `-A`, and `-h`. It then iterates `all_tests[]` and runs only categories whose `test_group` bit is present in `test_run_mask`. Because `test_run_mask` starts at zero, callers are expected to select groups explicitly with `-d`, `-o`, or `-A`.

The core FP flow builds special argument tables, walks descriptor arrays, loads scalar or vector lanes with raw values, executes one inline assembly wrapper, and prints raw operands/results. Compare operations run both non-dot and dot variants by toggling `do_dot`. Multiply-add/subtract groups use `do_aXp` and `do_dp` to cover `a{d|s}p` and `m{d|s}p` forms.

Division extension tests iterate fixed word or doubleword operand pairs, then repeat with dot-form CR updates. Floating conversion tests similarly repeat normal and dot forms. One-off instruction tests (`bpermd`, `xxsel`, `xxspltw`, `stdbrx`) prepare fixed operands and print direct results.

## Dependencies

The file depends on standard C headers, `<math.h>`, `<unistd.h>` for `getopt`, `<altivec.h>`, PPC/VSX inline assembly support, and the feature macros `HAS_VSX`, `VGP_ppc64le_linux`, and `__powerpc64__`. It is standalone with respect to project-local headers.

## Integration Points

The integration contract is stdout from the test executable, grouped by category names in `all_tests[]`. The command-line mask is an important integration point for Valgrind expected files because scalar division results can differ across ISA generations due to FPSCR/XER-related behavior. `__powerpc64__` controls 64-bit-only coverage for `bpermd`, `divde`, and `stdbrx`.

## Risks

- Default invocation with no `-d`, `-o`, or `-A` runs no categories despite the usage text saying default; harness callers must pass the intended option.
- Manual little-endian vector lane correction via `isLE` and `VECTOR_ADDR` is fragile.
- Floating-point edge results for NaNs, infinities, estimates, and FPSCR side effects can be hardware/compiler sensitive.
- Dot/OE forms rely on global flags; missing resets can contaminate later tests.
- The stdout-oriented oracle can miss semantic issues unless expected-output coverage is kept current.

## Test/Build Signals

Build success requires a PPC compiler accepting VSX inline assembly and `HAS_VSX`. Runtime signals include nonempty output when invoked with `-A`, stable category headers, no unsupported-mode exits, and sensible CR/XER output for both base and dot/OE division-extension forms. Memory cleanup of `spec_fargs` and `spec_sp_fargs` at exit is also part of the normal path.
