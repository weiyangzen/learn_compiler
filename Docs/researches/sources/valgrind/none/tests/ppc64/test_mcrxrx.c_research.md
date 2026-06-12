# Research: sources/valgrind/none/tests/ppc64/test_mcrxrx.c

## Purpose
Tests the Power9/ISA 3.0 `mcrxrx` instruction, which copies selected XER status bits (`OV`, `CA`, `OV32`, `CA32`) into a condition-register field. The test checks that Valgrind recognizes the instruction and transfers the bits into CR field 2 as expected.

## Important APIs/Data Structures
- `current_cr` and `current_xer` hold register snapshots after each instruction sequence.
- `dissect_cr_field` decodes a 4-bit CR field into `(LT)`, `(GT)`, `(EQ)`, and `(SO)` labels.
- `xer_strings` names XER bits, with the interesting status bits documented at indices 32, 33, 34, 44, and 45.
- `dissect_xer_raw` prints all set XER bits by name for comparison with the resulting CR field.

## Control Flow
When `HAS_ISA_3_00` is defined, `main` clears XER and runs four nested two-value loops for the relevant XER status bits. Each iteration builds an XER value, writes it with `mtxer`, reads it back with `mfxer`, executes `mcrxrx 2` under `.machine power9`, reads CR with `mfcr`, and prints the decoded XER-to-CR mapping. Without ISA 3.0 support, it prints `HAS_ISA_3_00 not detected.`

## Dependencies
- Gated by `HAS_ISA_3_00`.
- Uses PPC64 inline assembly for `mtxer`, `mfxer`, `mcrxrx`, and `mfcr`.
- Uses `.machine push`, `.machine power9`, and `.machine pop` so the assembler accepts `mcrxrx` even if broader flags are conservative.
- Standard C dependencies are limited to printing, strings, and `unistd.h`.

## Integration Points
- The file is a standalone Valgrind PPC64 regression with sibling `.vgtest`, `.stdout.exp`, and `.stderr.exp`.
- It complements broader ISA 3.0/3.1 tests by focusing on XER-to-CR side effects, not normal arithmetic outputs.
- Output strings are intentionally decoded rather than raw hex, making expected-output failures easier to interpret.

## Risks
- CR field offset math is easy to misread because PPC CR field numbering and bit order are non-obvious.
- `dissect_xer_raw` appends multiple names into a fixed 30-byte buffer; the current tested bits are few, but expanding coverage could overflow it.
- If assembler or Valgrind lacks Power9 instruction support, the test fails before semantic comparison.

## Test/Build Signals
- Supported runs print 16 `mcrxrx` lines mapping XER combinations to CR labels.
- Unsupported builds print `HAS_ISA_3_00 not detected.` and return zero.
- Expected output for the basename is the regression oracle.
