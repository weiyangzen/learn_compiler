# Research: sources/nasm/travis/test/avx512cd.json

## Purpose

This JSON file registers the AVX512CD NASM binary encoding test.

## Important APIs/Data Structures

The file is a single-object JSON array with these fields:

- `description`: `Test AVX512CD instructions`.
- `id`: `avx512cd`.
- `format`: `bin`.
- `source`: `avx512cd.asm`.
- `option`: `-O0 -DSRC`.
- `target`: one output object naming `avx512cd.bin`.

## Control Flow

The runner reads this metadata and assembles `avx512cd.asm` with `-O0 -DSRC`. The `SRC` define activates the instruction-assembly side of the `testcase` macro in the assembly file. The runner then uses `avx512cd.bin` as the produced binary artifact for comparison or update according to the harness rules.

## Dependencies

This file depends on the test runner's binary-format metadata contract and on `avx512cd.asm` being colocated in the test directory. The selected options depend on the assembly file's `SRC` macro branch.

## Integration Points

The `avx512cd` id provides the selector for targeted runs. The `source` and `target` fields connect the JSON metadata to the AVX512CD assembly corpus and its expected binary artifact.

## Risks

Unlike the VP2INTERSECT and BMM JSON files in this work item, this metadata has no separate `-DBIN` reference entry. That means the configured runner path here validates source assembly against the tracked output but does not define a second raw-byte emission run in this JSON. Changing the `-O0` optimization level could alter displacement or encoding choices if NASM has optimization-dependent behavior.

## Test/Build Signals

Passing status means the `avx512cd` test assembles with `-O0 -DSRC` and produces `avx512cd.bin`. Failures can come from malformed metadata, missing paths, or an AVX512CD encoding regression in the assembly source.
