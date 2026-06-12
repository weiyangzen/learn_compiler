# Research: sources/valgrind/none/tests/ppc64/ppc64_helpers.h

## Purpose
`ppc64_helpers.h` is shared infrastructure for Valgrind's ppc64 ISA tests, especially ISA 3.0, VSX, decimal floating-point, and decimal string/packed/zoned data tests. It centralizes register access macros, bit decoders, fixed operand tables, and table builders so individual instruction tests can print stable, human-readable results while keeping their instruction wrappers small.

## Important APIs/data structures
The low-level APIs are inline assembly macros for CR, XER, and FPSCR access: `SET_CR`, `SET_CR0_FIELD` through `SET_CR7_FIELD`, `GET_CR`, `SET_XER`, `GET_XER`, `SET_FPSCR_ZERO`, and `GET_FPSCR`. CR helpers include `extract_cr_rn`, `dissect_cr_rn`, and `dissect_cr`; FPSCR helpers include `dissect_fpscr`, `dissect_fpscr_rounding_mode`, `dissect_fpscr_result_value_class`, and `dissect_fpscr_dcmx_indicator`; XER helpers include `dissect_xer`.

The file defines static decode-name tables such as `fpscr_strings` and `xer_strings`, DFP operand tables `dfp128_vals` and `dfp64_vals`, shift/splat/pattern tables, and shared buffers. It also defines `dfp_val_t`, an endian-sensitive union for `_Decimal128` values and their upper/lower 64-bit words. Later sections build binary float, vector, character, packed decimal, national decimal, zoned decimal, and decimal-shift test tables.

## Control flow
This header has no `main`; included tests call its helpers directly. Register decoders read an input bitfield, mask known architectural fields, and print only Valgrind-relevant bits at low verbosity while exposing raw/full forms at higher verbosity. DFP decoding flows from `get_declet` through `dpb_to_bcd`, then into `dissect_dfp128_float` or `dissect_dfp64_float` to print sign, special values, exponent, and significand digits. Table builders allocate or fill arrays by nested loops over signs, exponent classes, mantissa patterns, decimal signs, and selected operand values.

## Dependencies
The header expects ppc64-oriented C compilation, Valgrind test definitions such as `verbose`, and `tests/malloc.h` for `memalign32`. It depends on compiler support for GNU inline assembly, `_Decimal128`, `uint64_t`, and ppc64 register constraints. Endianness-sensitive layouts use `VGP_ppc64le_linux`. Some table sizes and operand coverage depend on whether `EXHAUSTIVE_TESTS` is enabled.

## Integration points
Instruction test files include this helper when they need common operand tables, CR/FPSCR/XER formatting, or DFP/binary-float decoding. The generated text is compared against `.stdout.exp`/`.stderr.exp` files by Valgrind's testsuite. The DFP helper tables intentionally overlap with values used by `test_dfp*.c`, and comments note origins from VEX helper logic.

## Risks
Many functions are `static` in a header, so each includer gets private copies; this is appropriate for tests but can hide duplicate-symbol or stale-helper issues. The code relies on a caller-provided global `verbose`. Endian-sensitive unions and bit numbering are easy to break when changing layouts. The DFP declet and decimal encoders are specification-heavy; small mask or shift mistakes produce plausible but wrong output. Exhaustive mode can greatly expand output volume and invalidate expected files.

## Test/build signals
The strongest signals are successful compilation of ppc64 tests that include this header and unchanged expected output from the associated `.vgtest` cases. Build failures usually indicate unavailable decimal types, missing Valgrind test headers, unsupported ppc64 assembly, or absent architecture feature macros. Runtime output changes in CR, FPSCR, XER, or decoded DFP text should be treated as expected-output changes only after checking whether VEX behavior or architectural semantics changed.
