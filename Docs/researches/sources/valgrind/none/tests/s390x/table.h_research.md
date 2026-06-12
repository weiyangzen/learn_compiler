# Research: sources/valgrind/none/tests/s390x/table.h

## Purpose
Provides 256-byte translation tables for s390x translate-family tests. One table maps lowercase-like byte values to uppercase, and the other maps uppercase-like byte values to lowercase.

## Important APIs/Data Structures
Global arrays `touppercase[256]` and `tolowercase[256]` are byte lookup tables used by translation instructions. The arrays include ASCII-range mappings plus extended byte mappings relevant to the test data.

## Control Flow
The header contains data only; consumers index it through `tr`, `tre`, and related instruction tests.

## Dependencies
No includes or helper functions are required. It is a local data dependency for translation tests.

## Integration Points
Included by `tr.c` and `tre.c` to provide deterministic code pages for translate instructions.

## Risks
Because the arrays are definitions, including this header in multiple linked translation units would cause duplicate symbols. Any byte-table edit changes expected output for multiple tests.

## Test/Build Signals
Build/test signals come from consumers. Correct table data yields predictable translated strings in `tr` and `tre` outputs.
