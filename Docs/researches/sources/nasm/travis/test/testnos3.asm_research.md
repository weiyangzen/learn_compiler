# Research: sources/nasm/travis/test/testnos3.asm

## Purpose
Large 32-bit instruction coverage source intentionally assembled without S3-era instruction support to validate legacy opcode handling and diagnostics.

## Important APIs/Data Structures
- Assembly entry surface: NASM source file with 971 line(s) and no host-language functions.
- Mode/layout directives: `bits 64`.
- Preprocessor/macros/conditionals: macros none visible; conditionals none visible; directive tokens `bits`, `dq`.
- Instruction/data vocabulary starts with none visible.
- Labels/symbols visible near the front of the file: none visible.

## Control Flow
- NASM processes the file top to bottom: directives establish mode/sections or macro state, then instruction/data lines emit bytes, relocations, warnings, or errors.
- Coverage themes inferred from the visible source are prefix/size selection.

## Dependencies
- Depends on NASM parser, preprocessor, expression evaluator, instruction encoder, and selected output-format backend.
- Paired descriptor in this work item: `sources/nasm/travis/test/testnos3.json`.

## Integration Points
- Integrated as an input fixture consumed by the NASM Travis test runner described by adjacent JSON descriptors.
- The source validates assembler behavior through generated binary/object/stderr artifacts rather than by executing the generated code.

## Risks
- Risk concentrates in operand-size/address-size inference and warning/error expectations, because small parser or encoder changes can alter bytes or diagnostics.
- Golden-output sensitivity is high: optimization, encoding, relocation, or diagnostic wording changes can fail the paired test.
- The file is large, so coverage is broad but maintenance is harder; repetitive generated cases can hide one anomalous input.

## Test/Build Signals
- Build signal comes from assembling this file with paired descriptor `sources/nasm/travis/test/testnos3.json` and comparing declared outputs.
- Important outputs include instruction bytes, object records or relocations, section offsets, and stderr warnings/errors where applicable.
