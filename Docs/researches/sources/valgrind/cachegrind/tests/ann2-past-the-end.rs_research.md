# Research: sources/valgrind/cachegrind/tests/ann2-past-the-end.rs

## Purpose
This five-line fixture is used for `ann2` cases where profile data refers beyond the available source range.

## Important APIs/Data Structures
There are no APIs. The fixture data is five lines: `one` through `five`.

## Control Flow
No executable flow exists. The annotation path reads source and compares requested line positions against its length.

## Dependencies
It is listed with the rest of the `ann2` fixtures in Cachegrind `Makefile.am`.

## Integration Points
It checks the annotator's behavior for out-of-range source references from `ann2.cgout`.

## Risks
Adding lines could remove the intended past-the-end condition. Path and line endings also matter to expected output.

## Test/Build Signals
The relevant signal is a passing `ann2` test comparison.
