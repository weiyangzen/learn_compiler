# Research: sources/valgrind/cachegrind/tests/ann2-negatives.rs

## Purpose
This fifteen-line fixture supports `ann2` tests involving negative or unusual annotation positions in Cachegrind output.

## Important APIs/Data Structures
There are no APIs. The data is a stable sequence from `one` through `fifteen`.

## Control Flow
No runtime flow exists. `cg_annotate` reads this file while interpreting fixture `.cgout` records.

## Dependencies
It is distributed with `ann2.cgout`, `ann2.vgtest`, and expected output files.

## Integration Points
This file is one of several `ann2` source fixtures that exercise edge cases in source-line mapping.

## Risks
Changing line count or line text can hide or alter the edge-case mapping that the expected output documents.

## Test/Build Signals
Passing `ann2` expected-output checks indicate the fixture remains valid.
