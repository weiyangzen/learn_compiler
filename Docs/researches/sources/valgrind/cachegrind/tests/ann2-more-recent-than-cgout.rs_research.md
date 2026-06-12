# Research: sources/valgrind/cachegrind/tests/ann2-more-recent-than-cgout.rs

## Purpose
This short fixture exercises annotation behavior when the source file appears newer than the Cachegrind output being annotated.

## Important APIs/Data Structures
There are no APIs. The source consists of five lowercase lines from `one` to `five`.

## Control Flow
The file is passive source input. Test harness metadata and file timestamps drive the relevant behavior.

## Dependencies
It is included in the `ann2` fixture set by `Makefile.am`.

## Integration Points
It supports tests that check warnings or handling around source/output freshness in `cg_annotate`.

## Risks
Changing the file content or its intended timestamp relationship can mask freshness diagnostics.

## Test/Build Signals
Expected `ann2` stderr/post output is the validation signal, not compilation.
