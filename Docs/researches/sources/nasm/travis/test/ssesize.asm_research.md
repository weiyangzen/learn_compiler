# Research: sources/nasm/travis/test/ssesize.asm

## Purpose
Tests SSE scalar memory-size inference for `movss`, `movsd`, and `movhpd` variants.

## Important APIs/Data Structures
- Assembly entry surface: NASM source file with 14 line(s) and no host-language functions.
- Mode/layout directives: `section .bss`.
- Preprocessor/macros/conditionals: macros none visible; conditionals none visible; directive tokens `section`.
- Instruction/data vocabulary starts with `movd`, `xmm1,xmm0`, `[foo],xmm0`, `oword`, `xmm2,xmm3,8`, `xmm2,xmm3,byte`, `reso`.
- Labels/symbols visible near the front of the file: `_start`, `movdqa`, `cmppd`, `foo`.

## Control Flow
- NASM processes the file top to bottom: directives establish mode/sections or macro state, then instruction/data lines emit bytes, relocations, warnings, or errors.
- Coverage themes inferred from the visible source are section/object layout, SIMD/vector encoding, memory addressing, prefix/size selection.
- Section/segment declarations split output state and make relocation, symbol visibility, or object-format behavior part of the test.

## Dependencies
- Depends on NASM parser, preprocessor, expression evaluator, instruction encoder, and selected output-format backend.
- Paired descriptor in this work item: `sources/nasm/travis/test/ssesize.json`.

## Integration Points
- Integrated as an input fixture consumed by the NASM Travis test runner described by adjacent JSON descriptors.
- The source validates assembler behavior through generated binary/object/stderr artifacts rather than by executing the generated code.

## Risks
- Risk concentrates in operand-size/address-size inference and warning/error expectations, because small parser or encoder changes can alter bytes or diagnostics.
- Golden-output sensitivity is high: optimization, encoding, relocation, or diagnostic wording changes can fail the paired test.

## Test/Build Signals
- Build signal comes from assembling this file with paired descriptor `sources/nasm/travis/test/ssesize.json` and comparing declared outputs.
- Important outputs include instruction bytes, object records or relocations, section offsets, and stderr warnings/errors where applicable.
