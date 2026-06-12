# Research: sources/nasm/travis/test/avx10.2.asm

## Purpose

This file is a NASM binary-format regression test for AVX10.2 instruction encodings. The leading test metadata names the test `avx10.2`, requests `-fbin -oavx10.2.bin -O0 -DSRC`, and declares the expected artifacts as `stdout`, `stderr`, and `avx10.2.bin`. The body is a large encoding oracle: each `testcase` pairs an explicit byte sequence with one source instruction spelling, so the same file can either assemble the instruction stream or emit the reference bytes directly.

The source is explicitly 64-bit (`bits 64`) and contains 1,223 `testcase` invocations. Its coverage is concentrated on AVX10.2-era EVEX/VEX instruction forms for BF16, FP16/HF8/BF8 conversion, min/max/reduce/round/scale operations, dot-product operations, and scalar/vector conversion extensions.

## Important APIs/data structures

The central API is the local NASM macro:

- `%macro testcase 2` accepts two arguments: a byte-list expression and an instruction-source expression.
- When `BIN` is defined, the macro emits the first argument with `db %1`.
- When `SRC` is defined, the macro assembles the second argument as code.

The rest of the file is a flat data table. Each row has the form:

```asm
testcase { expected bytes }, { instruction operands }
```

Important encoded data patterns include:

- EVEX byte prefixes, usually beginning with `0x62`, including vector-length, masking, zeroing, map, W-bit, and register-extension bits.
- Explicit `{evex}` and `{vex}` decorators in selected source operands to force an encoding family where NASM might otherwise choose based on defaults.
- Opmask and zeroing operands such as `{k2}`, `{k7}`, and `{z}`.
- Broadcast forms such as `{1to4}`, `{1to8}`, `{1to16}`, and `{1to32}`.
- Register and memory operands spanning `xmm`, `ymm`, `zmm`, `k`, GP registers, simple `[rax]` addressing, and SIB/displacement forms such as `[rax+r14*8+0x10]` and `[rbp+r14*2+0x8]`.

## Control flow

There is no runtime control flow. Assembly-time control flow is entirely controlled by the macro preprocessor:

1. The harness defines either `SRC` or `BIN`.
2. Every `testcase` expands in file order.
3. In `SRC` mode, NASM assembles the instruction operand in the second macro argument.
4. In `BIN` mode, NASM emits the byte list in the first macro argument directly.
5. The generated binary from `SRC` mode can be compared with the direct byte binary from `BIN` mode.

Because the table is linear, each test row is independent except for the shared `bits 64` mode and the macro definition.

## Dependencies

This file depends on NASM's assembler, preprocessor, and instruction encoder. In particular, it exercises support for:

- AVX10.2 mnemonics such as `VADDBF16`, `VCMPBF16`, `VCVT2PH2BF8`, `VCVTBIASPH2HF8S`, `VPDPWUUDS`, `VRCPBF16`, `VREDUCEBF16`, `VSCALEFBF16`, `VSQRTBF16`, and `VSUBBF16`.
- EVEX-specific syntax: decorators, opmasks, zeroing, vector lengths, broadcast memory operands, and high register encodings.
- VEX-forced forms for a small number of legacy-looking instructions.
- Binary output mode, since the expected artifact is a raw `avx10.2.bin`.

It has no includes and no symbol dependencies on other assembly files.

## Integration points

The sibling JSON descriptor `sources/nasm/travis/test/avx10.2.json` integrates this assembly source with the Travis-style NASM test harness. That descriptor runs this file once with `-Ox -DSRC` to assemble the instruction spelling into `avx10.2.bin`, then again with `-O0 -DBIN` as a reference-byte run that does not update the checked output.

Within the broader NASM test system, this file functions as an encoder conformance fixture. Adding, removing, or reordering rows changes the raw binary stream and therefore changes the expected output relation managed by the JSON descriptor.

## Risks

- The two macro modes must stay equivalent. Any row whose byte list does not match the instruction encoding will fail the binary comparison, but the failure may only identify an offset rather than the semantic row.
- Optimization sensitivity is intentional: `SRC` mode uses `-Ox` in the JSON descriptor while the embedded comment mentions `-O0 -DSRC`. Encoding choices that vary by optimization level can make failures difficult to triage.
- Decorator-heavy forms are easy to mistype. A missing `{evex}`, `{k7}`, `{z}`, or broadcast decorator may still assemble but validate a different encoding.
- Addressing examples cover specific ModRM/SIB/displacement cases. Changing registers such as `rbp`, `r14`, or `rax` alters prefix and displacement bytes.
- The file is large and table-driven, so duplicate or near-duplicate rows can hide missing coverage for a related form.

## Test/build signals

Useful local signals for this file are:

- The file has 1,239 lines and 1,223 `testcase` rows.
- The macro and mode gates appear at the top of the file, before `bits 64`.
- Assembling with `-DSRC` should produce a binary stream from actual AVX10.2 source instructions.
- Assembling with `-DBIN` should produce the same binary stream by direct byte emission.
- A harness pass indicates NASM accepted every listed AVX10.2 syntax form and produced the exact expected bytes under the configured optimization mode.
