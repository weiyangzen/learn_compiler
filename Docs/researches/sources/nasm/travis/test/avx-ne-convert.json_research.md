# Research: sources/nasm/travis/test/avx-ne-convert.json

## Purpose
This descriptor registers the `avx-ne-convert.asm` binary fixture for AVX-NE-CONVERT instruction testing.

## Important APIs/Data Structures
The JSON array has a source test and a reference test. The source entry defines `id: "avx-ne-convert"`, `format: "bin"`, `source: "avx-ne-convert.asm"`, `option: "-Ox -DSRC"`, and output `avx-ne-convert.bin`. The reference entry points back with `ref: "avx-ne-convert"`, uses `option: "-O0 -DBIN"`, and sets `update: false`.

## Control Flow
The harness assembles the instruction forms with optimization enabled by `-Ox`, then assembles the expected byte stream at `-O0`. The ASM macro guarantees that the two passes emit comparable binary content.

## Dependencies
It depends on the test framework's `id`/`ref` model and binary output comparison. It also depends on `avx-ne-convert.asm` recognizing `SRC` and `BIN` defines and on NASM supporting AVX-NE-CONVERT syntax.

## Integration Points
This descriptor connects a small, focused instruction fixture to CI under the id `avx-ne-convert`. The output artifact is `avx-ne-convert.bin`.

## Risks
The source and reference passes intentionally use different optimization levels. If optimization changes instruction selection or encoding, this test will catch it, but diagnosis must account for the asymmetry. A missing `-DSRC` or `-DBIN` would invalidate the macro branch selection.

## Test/Build Signals
Passing means the optimized source assembly emits bytes equal to the literal reference. Failure points to AVX-NE-CONVERT parser/encoder behavior or descriptor option wiring.
