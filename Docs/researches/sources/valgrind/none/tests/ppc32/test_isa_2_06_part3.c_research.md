# Research: sources/valgrind/none/tests/ppc32/test_isa_2_06_part3.c

## Purpose

`test_isa_2_06_part3.c` is another Power ISA 2.06 Valgrind regression harness focused on VSX estimate, square-root, conversion, test-divide/test-square-root, population-count, and scalar division extension instructions. It complements the adjacent ISA 2.06 test parts by covering instruction forms and edge cases not handled in part 2.

## Important APIs and Data Structures

- Build guard: instruction tests are compiled under `HAS_VSX`.
- Register bindings and state macros mirror the other PPC VSX tests: `r14`-`r17`, `f14`-`f17`, `SET_CR`, `SET_XER`, `GET_CR`, `GET_XER`, and `SET_FPSCR_ZERO`.
- Floating data setup uses `register_farg()`, `register_sp_farg()`, `build_special_fargs_table()`, `spec_fargs`, and `spec_sp_fargs`.
- Test descriptors include `vx_fp_test_t`, `vx_intToFp_test_t`, `div_ext_test_t`, and `test_table_t`.
- Instruction wrapper groups include `xvredp`, `xsredp`, reciprocal-square-root estimates, vector/scalar square-root tests, many `xvcv*`/`xscv*` conversion instructions, round-to-integer instructions, `divwe`, optional 64-bit `divdeu`, `ftsqrt`, and `popcntw`.

## Control Flow

`main()` accepts the same `-d`, `-o`, `-A`, and `-h` option scheme as part 2. It selects entries from `all_tests`, prints their descriptions, and calls the associated category runner.

Each category runner iterates a descriptor table. One-argument VSX tests feed special floating values through conversion, reciprocal, square-root, absolute, negate, and rounding instructions. Integer-to-floating conversion tests populate vector registers from integer patterns and print lane results. `test_div_extensions()` iterates word and optional doubleword division cases while preserving condition and exception-register results. `test_vx_tdivORtsqrt()` records CR fields from scalar/vector test-divide and test-square-root instructions. `test_ftsqrt()` explicitly extracts CR1 after `ftsqrt`.

## Dependencies

The file depends on PPC VSX inline assembly, GNU register variable support, `<altivec.h>`, `getopt()`, and libc allocation. Compilation and available test cases depend on `HAS_VSX`, `__powerpc64__`, and `VGP_ppc64le_linux`. Floating behavior depends on the target's FPSCR and Valgrind's emulation of reciprocal and square-root estimate instructions.

## Integration Points

This file feeds Valgrind's PPC instruction test suite through textual stdout traces. The shared option scheme and `SCALAR_DIV_INST`/`OTHER_INST` grouping allow test runners to select outputs that differ by ISA generation or expected-file family. It also reuses the jm-insns-style floating special-value generation pattern used elsewhere in the PPC tests.

## Risks

Estimate instructions are inherently approximate, so overly strict bitwise checks would be fragile; the code uses masks/tolerances for some estimate paths. FPSCR and CR extraction must be reset before each instruction or prior tests can contaminate output. Endianness affects vector element addressing, and 64-bit-only instruction coverage must remain guarded. The `popcntw` output differs in formatting and operand size between PPC32 and PPC64.

## Test and Build Signals

Expected build signals are clean compilation on VSX-capable PPC configurations and conditional exclusion where VSX is unavailable. Runtime signals include stable printed result blocks for VSX one-argument operations, integer-to-float conversions, division extensions, `ftsqrt`, vector/scalar test-divide/test-square-root, and `popcntw`, with command-line masks selecting the intended subset.
