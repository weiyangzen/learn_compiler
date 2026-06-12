# Research: sources/valgrind/none/tests/amd64/shrld.c

## Purpose
This test exercises double-precision shift instructions `shld` and `shrd` across 64-, 32-, and 16-bit operand widths for shift counts 0 through 259. It captures result values and relevant flags to validate count masking and flag semantics.

## Important APIs/Data Structures
Global variables (`data`, `xtra`, `amt`, `flags_in`, `result`, `flags_out`) communicate with assembly helpers. `shld64`, `shld32`, `shld16`, `shrd64`, `shrd32`, and `shrd16` load globals, install input flags with `popfq`, run the shift with `%cl`, store the result, and save flags. OSZACP mask constants define the printed flag subset.

## Control Flow
`main()` runs six loops: left 64/32/16 and right 64/32/16. For each count, it resets data and flags, invokes the corresponding helper, masks out architecturally undefined or intentionally ignored flags for larger counts, and prints count, result, and masked flags.

## Dependencies
The file uses `<stdio.h>`, top-level amd64 assembly, `pushfq`/`popfq`, and absolute global symbol references.

## Integration Points
The amd64 makefile distributes `shrld.stderr.exp`, `shrld.stdout.exp`, and `shrld.vgtest`, builds `shrld`, and links it with `@LDFLAG_NO_PIE@`.

## Risks
Absolute symbol references require non-PIE linking. Some flags are undefined for certain counts, so the masking logic must remain aligned with architectural expectations. Count handling differs by operand width and is the main regression surface.

## Test/Build Signals
Success is deterministic stdout grouped by direction and width. Unexpected flag bits or result changes identify shift translation regressions.
