# Research: sources/valgrind/cachegrind/tests/x86/filter_stderr

## Purpose
This wrapper filter reuses the generic Cachegrind stderr filter for x86-specific tests.

## Important APIs/Data Structures
It is a `/bin/sh` script whose only operational command is `../filter_stderr`.

## Control Flow
When invoked, the script delegates all input processing to the parent directory's `filter_stderr`.

## Dependencies
It depends on the generic Cachegrind filter being present one directory above.

## Integration Points
The x86 `.vgtest` files can reference a local `filter_stderr` name while sharing common normalization behavior.

## Risks
If the parent filter changes, x86 stderr normalization changes too. If tests require x86-specific filtering later, this wrapper would need expansion.

## Test/Build Signals
Passing x86 Cachegrind stderr comparisons validate the delegation.
