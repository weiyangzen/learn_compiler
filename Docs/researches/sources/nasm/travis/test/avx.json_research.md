# Research: sources/nasm/travis/test/avx.json

## Purpose
This JSON descriptor registers the compact AVX assembly fixture as a binary comparison test.

## Important APIs/Data Structures
The descriptor is a two-entry array. The first entry defines `id: "avx"`, `format: "bin"`, `source: "avx.asm"`, `option: "-Ox"`, and output `avx.bin`. The second entry uses `ref: "avx"`, `option: "-O0"`, and `update: false`.

## Control Flow
The source is assembled once with optimization enabled and once without optimization. Unlike the APX fixtures in this work item, `avx.asm` has no `SRC`/`BIN` macro switch; both passes assemble the same source text and the harness compares whether the resulting binary remains equivalent.

## Dependencies
It depends on the test runner's binary output comparison and reference linking through `ref`. It depends indirectly on NASM's AVX parser, encoder, and optimizer preserving equivalent output for this source.

## Integration Points
This descriptor exposes `avx.asm` to the CI/test suite under the id `avx`. The output artifact `avx.bin` is the comparison target between optimized and unoptimized assembler modes.

## Risks
Because both entries use the same source file, this test detects optimization-level differences rather than literal expected byte drift. A future instruction-selection optimization could change bytes while preserving semantics; this descriptor treats that as a test-visible change unless the baseline policy is revised.

## Test/Build Signals
Passing means `-Ox` and `-O0` produce matching binary output for the listed AVX instructions. Failure indicates an optimization-sensitive encoding difference, parser issue, or descriptor wiring problem.
