# Research: sources/nasm/test/iftoken.pl

## Purpose
Generates `iftoken.asm`-style source that enumerates `%iftoken` and `%ifempty` cases with and without trailing comments.

## Important APIs/Data Structures
Important Perl elements include subroutines none visible, arrays `list`, `tests`, and modules none visible. The primary data is generated NASM source text or, for the harness, parsed `Testname` records and per-test output directories.

## Control Flow
The script prints test-driver metadata, macro definitions, and then iterates over token examples and predicate names to emit both normal and comment-terminated `%if...` blocks.

## Dependencies
This file depends on Perl and the modules or built-ins visible in the source (`rand`, loops, and standard output). Generated fixtures depend on NASM accepting the emitted syntax.

## Integration Points
Its output is the checked-in `iftoken.asm`-style fixture used by the NASM preprocessor test harness.

## Risks
Key risks are quoting and comma/operator examples are easy to change accidentally, which would reduce coverage of ambiguous token streams.

## Test/Build Signals
A useful signal is regenerated assembly matching expected `%iftoken`/`%ifempty` coverage and assembling to the expected text output.
