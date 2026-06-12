# Research: sources/nasm/travis/test/avx2.json

## Purpose

This JSON file registers the AVX2 NASM regression test. It tells the Travis-style NASM test runner to assemble `avx2.asm` and produce `avx2.bin`.

## Important APIs/Data Structures

The file is a single-element JSON array. Its object fields define the test contract:

- `description`: human-readable label, `Test AVX2 instructions (from gas testsuite)`.
- `id`: stable runner identifier, `avx2`.
- `source`: source assembly file, `avx2.asm`.
- `option`: assembler flags, `-DSRC -Ox`.
- `target`: output list containing `{ "output": "avx2.bin" }`.

There is no explicit `format` field in this entry, unlike some newer AVX-512 JSON files in this work item.

## Control Flow

The test runner reads the array, selects the object by `id` or as part of the full suite, invokes NASM on `avx2.asm` with `-DSRC -Ox`, and compares or records the named binary output. The `-DSRC` define activates the instruction-assembly half of the macro in the assembly file.

## Dependencies

This file depends on the runner understanding NASM test metadata fields: `description`, `id`, `source`, `option`, and `target`. It also depends on `avx2.asm` being in the same test directory and on `avx2.bin` being the expected binary artifact name.

## Integration Points

The JSON object is the bridge between the repository test harness and the assembly corpus. Any runner filtering, target update, or binary comparison step uses the `id` and `target` values here. The `option` field determines which macro branch in `avx2.asm` is active.

## Risks

Changing `id`, `source`, or `target` can disconnect the test from existing runner filters or expected artifacts. Changing `-DSRC` would alter the macro path and could turn the test from an assembler encoding check into a raw-byte emission check. Changing `-Ox` may affect encoding choices if NASM has optimization-sensitive instruction or displacement encodings.

## Test/Build Signals

The primary signal is that the `avx2` test assembles successfully and emits `avx2.bin`. A failure points either to invalid metadata, missing source/output paths, or an AVX2 parser/encoder regression in the assembly file.
