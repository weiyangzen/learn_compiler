# Research: sources/valgrind/none/tests/solaris/filter_coredump_many_threads_stderr

## Purpose
Adapts the generic Solaris stderr filter for the many-thread coredump test by hiding an amd64-specific top frame spelling difference.

## Important APIs/Data Structures
It executes `./filter_stderr` and pipes through `sed` to replace `smt_pause` with `???`.

## Control Flow
All incoming stderr first goes through the local generic filter, then one extra substitution is applied.

## Dependencies
Depends on the sibling `filter_stderr` script and `sed`.

## Integration Points
Used by the coredump-many-threads `.vgtest` path to keep stack-frame diagnostics comparable across Solaris/amd64 variants.

## Risks
It assumes `filter_stderr` is executable from the current test directory. If Valgrind changes the top frame text again, the expected output can drift.

## Test/Build Signals
Success is silent filtering with only normalized stderr passed downstream.
