# Research: sources/valgrind/cachegrind/tests/filter_cachesim_discards

## Purpose
This shell filter normalizes Cachegrind stderr for tests involving cache simulator discard messages by anonymizing build/test paths.

## Important APIs/Data Structures
It uses `/bin/sh`, `dirname`, the sibling `filter_stderr`, and `sed`.

## Control Flow
The script computes its directory, pipes generic filtered stderr through `sed`, and replaces any absolute prefix ending in `/tests/` with `/.../tests/`.

## Dependencies
It depends on `filter_stderr` in the same directory and standard Unix `sed`.

## Integration Points
Tests can name this script as their stderr filter to remove machine-specific paths while preserving the test-relative suffix.

## Risks
The regular expression is broad and assumes paths contain `/tests/`. Path formats on unusual systems may not normalize as expected.

## Test/Build Signals
Passing tests that use this filter show stderr normalization remains compatible with expected files.
