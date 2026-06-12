# Research: sources/nasm/travis/test/movd64.asm

## Purpose
Covers 64-bit `movd`/`movq` MMX transfer encodings, including conditional invalid-size cases guarded by `ERROR`.

## Important APIs/Data Structures
- Assembly entry surface: NASM source file with 19 line(s) and no host-language functions.
- Mode/layout directives: `bits 64`.
- Preprocessor/macros/conditionals: macros none visible; conditionals `%ifdef`, `%endif`; directive tokens `bits`, `%ifdef`, `%endif`.
- Instruction/data vocabulary starts with `movd`, `movq`.
- Labels/symbols visible near the front of the file: none visible.

## Control Flow
- NASM processes the file top to bottom: directives establish mode/sections or macro state, then instruction/data lines emit bytes, relocations, warnings, or errors.
- Coverage themes inferred from the visible source are SIMD/vector encoding, memory addressing, prefix/size selection.
- Conditional assembly blocks alter the effective instruction stream when command-line symbols such as `ERROR` are defined.

## Dependencies
- Depends on NASM parser, preprocessor, expression evaluator, instruction encoder, and selected output-format backend.
- Paired descriptor in this work item: `sources/nasm/travis/test/movd64.json`.

## Integration Points
- Integrated as an input fixture consumed by the NASM Travis test runner described by adjacent JSON descriptors.
- The source validates assembler behavior through generated binary/object/stderr artifacts rather than by executing the generated code.

## Risks
- Risk concentrates in operand-size/address-size inference and warning/error expectations, because small parser or encoder changes can alter bytes or diagnostics.
- Golden-output sensitivity is high: optimization, encoding, relocation, or diagnostic wording changes can fail the paired test.
- Some paths are intentionally invalid, so pass/fail interpretation depends on the exact descriptor options and defined symbols.

## Test/Build Signals
- Build signal comes from assembling this file with paired descriptor `sources/nasm/travis/test/movd64.json` and comparing declared outputs.
- Important outputs include instruction bytes, object records or relocations, section offsets, and stderr warnings/errors where applicable.
