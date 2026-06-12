# Research: sources/nasm/travis/test/avx512bmm.json

## Purpose

This JSON file registers the AVX512BMM instruction encoding test and its byte-reference companion run.

## Important APIs/Data Structures

The file contains a two-object JSON array:

- Primary object: `id` is `avx512bmm`, `format` is `bin`, `source` is `avx512bmm.asm`, `option` is `-Ox -DSRC`, and the target output is `avx512bmm.bin`.
- Reference object: `ref` is `avx512bmm`, `option` is `-O0 -DBIN`, and `update` is `false`.

The primary object describes how to assemble instruction syntax. The reference object reuses that identity while switching to the raw-byte macro branch.

## Control Flow

The test runner loads the primary object and assembles the source file in `SRC` mode. The referenced object provides a second run in `BIN` mode, preventing updates while emitting the embedded expected bytes.

## Dependencies

This metadata depends on runner support for binary-format tests, referenced entries, and the `update` guard. It depends on `avx512bmm.asm` exposing matching `SRC` and `BIN` paths through its macro.

## Integration Points

The `avx512bmm` id is the stable selector for this test. The `source` and `target` fields connect the runner to `avx512bmm.asm` and `avx512bmm.bin`. The options decide whether NASM is validating instruction encoding or emitting the byte oracle.

## Risks

Incorrect `ref` wiring would make the byte-reference run fail or point at the wrong primary test. Removing `-DSRC` or `-DBIN` would break the macro contract. Changing `update: false` could allow the reference path to overwrite expected output, reducing its value as an oracle.

## Test/Build Signals

Passing status means the `avx512bmm` binary test assembles and the reference run remains stable. Metadata-level failures show up as unknown ids, missing artifacts, or a source file that cannot be found by the runner.
