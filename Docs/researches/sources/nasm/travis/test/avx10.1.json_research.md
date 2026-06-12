# Research: sources/nasm/travis/test/avx10.1.json

## Purpose

`avx10.1.json` is the test manifest for the AVX10.1 byte-exact assembly fixture. It defines two runner variants for the same logical test: one assembles the instruction source form, and the other emits the expected byte stream embedded in the assembly file.

The manifest exists to connect `avx10.1.asm`'s `SRC` and `BIN` macro modes to the NASM regression runner.

## Important APIs and Data Structures

- The top-level value is a JSON array with two test objects.
- The primary object has `description: "Test AVX10.1 instructions (-Ox)"`, `id: "avx10.1"`, `format: "bin"`, `source: "avx10.1.asm"`, `option: "-Ox -DSRC"`, and target output `avx10.1.bin`.
- The secondary object has `description: "Test AVX10.1 instructions (-O0)"`, `ref: "avx10.1"`, `option: "-O0 -DBIN"`, and `update: false`.
- `id` names the canonical reference-producing test; `ref` points the second variant at that same reference identity.

## Control Flow

The runner first assembles `avx10.1.asm` in source mode by defining `SRC` and enabling `-Ox`. In that mode, the assembly file's `testcase` macro emits the instruction operand from each row, so NASM's encoder generates the binary output.

The runner then assembles a second variant with `-O0 -DBIN`. In byte mode, the same `testcase` macro emits the expected byte lists through `db`. Because this variant uses `ref: "avx10.1"` and `update: false`, it is a comparison/check path rather than an independent reference update path.

## Dependencies

This manifest depends directly on `sources/nasm/travis/test/avx10.1.asm` and on the test runner's support for `id`, `ref`, `format`, `source`, `option`, `target`, and `update`. It also depends on NASM preprocessor defines being passed exactly as command-line options, because the assembly macro is controlled by `SRC` and `BIN`.

The manifest depends behaviorally on flat binary output. Object-file formats would add relocation and container concerns that are irrelevant to byte-for-byte opcode validation.

## Integration Points

- `option: "-Ox -DSRC"` selects the real encoder path and enables optimization/relaxation choices for the source instruction stream.
- `option: "-O0 -DBIN"` selects the explicit expected-byte stream and avoids optimizer interference in the `db` reference path.
- `ref: "avx10.1"` links the second variant to the primary test's reference artifact.
- `update: false` protects the expected-byte variant from rewriting the canonical reference.
- `target.output: "avx10.1.bin"` gives the runner the binary artifact name used for comparison.

## Risks

Swapping or dropping `SRC` and `BIN` would make the paired assembly macro emit the wrong side of each test row or no payload at all. Removing `update: false` from the reference variant risks allowing the `db` stream to overwrite expected results in workflows that update fixtures. Changing `-Ox` or `-O0` can mask or introduce differences in encoding selection, especially for forms where NASM has multiple legal encodings.

The two entries intentionally share one logical reference via `ref`. Treating them as independent tests would weaken the byte-for-byte comparison between source-encoded instructions and the embedded expected byte data.

## Test and Build Signals

A passing signal is that both manifest entries parse, `avx10.1.asm` assembles in `SRC` and `BIN` modes, and the resulting flat binary matches the `avx10.1` reference. Manifest failures generally appear as missing defines, incorrect source path, malformed JSON, unexpected reference update behavior, or binary mismatches caused by AVX10.1 parser/encoder regressions.
