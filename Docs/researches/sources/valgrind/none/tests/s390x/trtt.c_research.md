# Research: sources/valgrind/none/tests/s390x/trtt.c

## Purpose
Tests `trtt` translate-and-test operation for 16-bit source elements translated through a table to 16-bit destination elements. It checks zero-length, no-match, and match cases plus architectural register updates.

## Important APIs/Data Structures
A `trtt_regs` struct captures source address, remaining length, destination address, table address, test-byte/test-halfword, and CC after inline assembly. Global `tran_table`, `src`, and `des` arrays provide fixed data for deterministic output.

## Control Flow
`main()` asserts destination/source sizing, runs zero-length cases, runs nonmatching translations, clears part of `des`, then runs matching translations expected to stop with CC 1. `run_test()` validates unchanged table address and consistent source/destination increments before printing translated values.

## Dependencies
Uses `<stdio.h>`, `<stdint.h>`, `<string.h>`, `<assert.h>`, aligned translation tables, and s390x inline assembly with register-bound operands.

## Integration Points
Contributes to s390x extended translation instruction coverage, especially mixed-width source/destination update rules for `trtt`.

## Risks
The address increment formulas differ by element width and are easy to regress. Some diagnostics are printed rather than enforced with asserts, so regression harness output comparison is the primary signal.

## Test/Build Signals
Passing output includes translated-byte counts, translated values, and no update-diagnostic or CC-diagnostic lines. Build requires assembler support for the instruction mnemonic.
