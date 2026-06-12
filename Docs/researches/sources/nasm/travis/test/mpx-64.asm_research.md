# Research: sources/nasm/travis/test/mpx-64.asm

## Purpose
Provides a broad 64-bit Intel MPX instruction encoding matrix over BND registers, memory addressing forms, branches, calls, loads, stores, and status operations.

## Important APIs/Data Structures
- Assembly entry surface: NASM source file with 119 line(s) and no host-language functions.
- Mode/layout directives: `BITS 64`.
- Preprocessor/macros/conditionals: macros none visible; conditionals none visible; directive tokens `bits`.
- Instruction/data vocabulary starts with `bndmk`, `bndmov`, `bndcl`, `bndcu`, `bndcn`, `bndstx`, `bndldx`, `ret`, `call`, `jmp`, `jno`, `bnd`.
- Labels/symbols visible near the front of the file: `bnd`, `foo`.

## Control Flow
- NASM processes the file top to bottom: directives establish mode/sections or macro state, then instruction/data lines emit bytes, relocations, warnings, or errors.
- Coverage themes inferred from the visible source are control transfer encoding, memory addressing, prefix/size selection.

## Dependencies
- Depends on NASM parser, preprocessor, expression evaluator, instruction encoder, and selected output-format backend.
- Paired descriptor in this work item: `sources/nasm/travis/test/mpx-64.json`.

## Integration Points
- Integrated as an input fixture consumed by the NASM Travis test runner described by adjacent JSON descriptors.
- The source validates assembler behavior through generated binary/object/stderr artifacts rather than by executing the generated code.

## Risks
- Risk concentrates in operand-size/address-size inference and warning/error expectations, because small parser or encoder changes can alter bytes or diagnostics.
- Golden-output sensitivity is high: optimization, encoding, relocation, or diagnostic wording changes can fail the paired test.

## Test/Build Signals
- Build signal comes from assembling this file with paired descriptor `sources/nasm/travis/test/mpx-64.json` and comparing declared outputs.
- Important outputs include instruction bytes, object records or relocations, section offsets, and stderr warnings/errors where applicable.
