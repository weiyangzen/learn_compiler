# Research: sources/nasm/travis/test/prefix66.asm

## Purpose
Tests explicit `o16`/`o32` operand-size prefixes on conditional jumps, loop/jecxz, and call encodings.

## Important APIs/Data Structures
- Assembly entry surface: NASM source file with 26 line(s) and no host-language functions.
- Mode/layout directives: `BITS 16`, `BITS 32`, `BITS 64`.
- Preprocessor/macros/conditionals: macros none visible; conditionals none visible; directive tokens `bits`.
- Instruction/data vocabulary starts with `cmp`.
- Labels/symbols visible near the front of the file: `o16`, `o32`.

## Control Flow
- NASM processes the file top to bottom: directives establish mode/sections or macro state, then instruction/data lines emit bytes, relocations, warnings, or errors.
- Coverage themes inferred from the visible source are prefix/size selection.

## Dependencies
- Depends on NASM parser, preprocessor, expression evaluator, instruction encoder, and selected output-format backend.
- Paired descriptor in this work item: `sources/nasm/travis/test/prefix66.json`.

## Integration Points
- Integrated as an input fixture consumed by the NASM Travis test runner described by adjacent JSON descriptors.
- The source validates assembler behavior through generated binary/object/stderr artifacts rather than by executing the generated code.

## Risks
- Risk concentrates in operand-size/address-size inference and warning/error expectations, because small parser or encoder changes can alter bytes or diagnostics.
- Golden-output sensitivity is high: optimization, encoding, relocation, or diagnostic wording changes can fail the paired test.

## Test/Build Signals
- Build signal comes from assembling this file with paired descriptor `sources/nasm/travis/test/prefix66.json` and comparing declared outputs.
- Important outputs include instruction bytes, object records or relocations, section offsets, and stderr warnings/errors where applicable.
