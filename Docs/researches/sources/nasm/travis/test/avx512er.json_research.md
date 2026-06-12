# Research: sources/nasm/travis/test/avx512er.json

## Purpose

This JSON file registers the AVX512ER NASM binary encoding test.

## Important APIs/Data Structures

The top-level value is a single-object JSON array. The object defines:

- `description`: `Test AVX512ER instructions`.
- `id`: `avx512er`.
- `format`: `bin`.
- `source`: `avx512er.asm`.
- `option`: `-O0 -DSRC`.
- `target`: one output object naming `avx512er.bin`.

## Control Flow

The test runner loads the metadata, assembles `avx512er.asm` with `-O0 -DSRC`, and treats `avx512er.bin` as the generated binary target. The `SRC` define selects the instruction-assembly branch in the assembly file's macro.

## Dependencies

This metadata depends on the test runner's support for binary outputs and NASM option strings. It also depends on the assembly file's relative path and on its `SRC` preprocessor behavior.

## Integration Points

The `avx512er` id is the stable test selector. The source and target fields connect the runner to the AVX512ER assembly corpus and binary artifact.

## Risks

This JSON defines only the `SRC` run and does not include a second `ref` entry for `-DBIN`. That keeps the metadata simple but means the raw-byte macro path is not separately registered here. Changing the optimization option may affect displacement or encoding choices if NASM selects shorter encodings under a different optimization mode.

## Test/Build Signals

Passing status means the runner can assemble `avx512er.asm` under `-O0 -DSRC` and produce `avx512er.bin`. Failures usually indicate bad metadata, missing files, or AVX512ER parser/encoder changes exposed by the source file.
