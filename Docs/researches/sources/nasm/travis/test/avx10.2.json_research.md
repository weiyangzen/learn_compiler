# Research: sources/nasm/travis/test/avx10.2.json

## Purpose

This JSON file registers the AVX10.2 assembly fixture with the NASM Travis test harness. It describes two related binary-format runs for `avx10.2.asm`: one run assembles the source instructions, and the second run emits the embedded reference byte stream. Together they validate that NASM's instruction encoder matches the byte oracle carried by the assembly file.

## Important APIs/data structures

The file is a JSON array containing two test objects.

The first object defines the primary test:

- `description`: labels the run as `Test AVX10.2 instructions (-Ox)`.
- `id`: names the test `avx10.2`.
- `format`: sets the output format to `bin`.
- `source`: points at `avx10.2.asm`.
- `option`: passes `-Ox -DSRC`, selecting optimized assembly of the instruction side of each macro row.
- `target`: declares `avx10.2.bin` as the produced output.

The second object defines a related reference run:

- `description`: labels the run as `Test AVX10.2 instructions (-O0)`.
- `ref`: links back to the primary `avx10.2` test instead of repeating the full target definition.
- `option`: passes `-O0 -DBIN`, selecting direct byte emission from each macro row.
- `update`: is `false`, marking this run as a comparator/reference path rather than an output update source.

## Control flow

The harness-level flow implied by the descriptor is:

1. Load the primary object and assemble `avx10.2.asm` as raw binary with `-Ox -DSRC`.
2. Produce `avx10.2.bin` from the source instruction spellings.
3. Load the second object as a reference to `avx10.2`.
4. Reassemble the same source file with `-O0 -DBIN`.
5. Use the direct-byte macro path as a non-updating reference for the primary output.

The JSON contains no executable logic itself; its control flow comes from the test harness interpreting `id`, `ref`, `option`, `target`, and `update`.

## Dependencies

This descriptor depends directly on `sources/nasm/travis/test/avx10.2.asm` and on the test harness understanding NASM test metadata fields. The assembly source must honor the `SRC` and `BIN` preprocessor symbols used here. The harness must also support:

- `bin` output format selection.
- A `target` array with an `output` filename.
- Cross-test references through `ref`.
- The `update: false` flag for reference-only runs.
- Passing the configured `option` string through to NASM.

## Integration points

This file is the bridge between the table-driven assembly fixture and automated testing. The primary object exposes the generated artifact name, while the reference object ties a second invocation to the same test identity. The descriptor is therefore responsible for ensuring both macro modes in `avx10.2.asm` participate in one validation scenario.

The integration is intentionally narrow: both entries point to the same source file and differ only in options and update behavior. Any change to the assembly file's macro symbols, output name, or desired optimization level must be reflected here.

## Risks

- The first run uses `-Ox -DSRC` while the second uses `-O0 -DBIN`. This is useful for catching optimized encoder behavior, but any optimization-dependent encoding policy must remain deliberate.
- If `source` or `target.output` is renamed without updating this descriptor, the harness will fail to find the fixture or compare the wrong artifact.
- If `update` were changed to `true` on the reference run, the byte-emission path could overwrite expected output rather than serving as a guard.
- The `ref` field assumes the primary object's `id` remains `avx10.2`; changing one without the other breaks the pairing.
- Since both test objects rely on macro symbols, changing `avx10.2.asm` from `SRC`/`BIN` gates to different names would silently invalidate the options here.

## Test/build signals

Healthy signals for this descriptor are:

- The JSON parses as an array of two objects.
- The primary object contains `id: avx10.2`, `format: bin`, `source: avx10.2.asm`, `option: -Ox -DSRC`, and target output `avx10.2.bin`.
- The reference object contains `ref: avx10.2`, `option: -O0 -DBIN`, and `update: false`.
- A passing harness run indicates that the source-instruction assembly path and the direct-byte reference path produce the same binary payload for the AVX10.2 fixture.
