# Research: sources/valgrind/none/tests/ppc64/test_dfp5.c

## Purpose
`test_dfp5.c` covers DFP significance tests and conversions between DFP densely packed decimal encodings and BCD-style encodings. It checks `dtstsf`, `dtstsfq`, `ddedpd`, `ddedpdq`, `denbcd`, and `denbcdq`.

## Important APIs/data structures
`dfp_val_t` is the central raw-value union for `_Decimal64`, `_Decimal128`, a 64-bit word, and endian-sensitive 128-bit word pairs. The instruction wrappers are `_test_dtstsf`, `_test_dtstsfq`, `_test_ddedpd`, `_test_ddedpdq`, `_test_denbcd`, and `_test_denbcdq`. `HWord_t` tracks host word size for ppc32/ppc64 compatibility.

The operand tables include `dfp128_vals`, `dfp64_vals`, `bcd64_vals`, and `bcd128_vals`. Descriptor tables split the file into DPD-to-BCD, BCD-to-DPD, and significance-test groups. BF constants and reference-significance values drive CR predicate coverage.

## Control flow
`test_dfp_test_significance_ops` iterates DFP values, reference significand values, and selected BF values. It clears FPSCR/CR/XER, calls the significance-test wrapper by pointer, extracts the chosen CR field, and prints the result.

`test_dfp_ddedpd_ops` iterates DFP values and SP values 0 through 3, calls the DPD-to-BCD wrapper, and prints raw input/result words. `test_dfp_denbcd_ops` chooses the BCD table based on precision, iterates every BCD value with S values 0 and 1, encodes to DFP, and prints raw words. `main` runs significance, DPD-to-BCD, and BCD-to-DPD groups when `HAS_DFP` is defined.

## Dependencies
The file depends on DFP C types, ppc DFP assembler support, GNU inline assembly, ppc CR/XER/FPSCR access, and endian macros for 128-bit layout. Like `test_dfp4.c`, it passes 128-bit operands by address to avoid ABI-alignment problems and compiler notes on newer GCC versions.

## Integration points
This is the final listed DFP test and covers instructions not represented by arithmetic or predicate files: decimal digit extraction/encoding and significance predicates. Expected output validates raw conversion bit patterns and CR field writes under Valgrind.

## Risks
The BCD tables intentionally omit duplicate decode results, so table changes require understanding the round-trip relationship described in comments. `denbcd` output may be "close to" the original DFP value after a nibble shift rather than a direct identity transform, so tests should be interpreted as fixed instruction-output coverage, not a high-level decimal round-trip assertion. BF coverage is selected, not exhaustive.

## Test/build signals
Without DFP support, the test prints `HAS_DFP not detected.`. Supported runs print headings for significance, DPD-to-BCD, and BCD-to-DPD instructions. Build failures indicate DFP assembler/type problems. Runtime output differences identify CR predicate changes, DPD/BCD conversion modeling regressions, or raw layout/endianness mistakes.
