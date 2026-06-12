# Research: sources/nasm/travis/test/masmdisp.asm

## Purpose
Checks MASM syntax compatibility for procedure declarations, segment syntax, `ptr` operands, `offset`, bracketed displacement forms, and segment overrides in 64-bit output.

## Important APIs/Data Structures
- Assembly entry surface: NASM source file with 40 line(s) and no host-language functions.
- Mode/layout directives: `bits 64`, `_TEXT	segment`, `_DATA	segment`, `segment _BSS nobits`.
- Preprocessor/macros/conditionals: macros none visible; conditionals none visible; directive tokens `%use`, `global`, `bits`, `segment`, `proc`, `endp`, `dd`, `resd`.
- Instruction/data vocabulary starts with `mov`, `lea`, `ret`, `ends`.
- Labels/symbols visible near the front of the file: `_TEXT`, `fproc`, `nproc`, `_DATA`, `nxx`, `foo`, `bar`, `xyzzy`, `_BSS`.

## Control Flow
- NASM processes the file top to bottom: directives establish mode/sections or macro state, then instruction/data lines emit bytes, relocations, warnings, or errors.
- Coverage themes inferred from the visible source are macro/preprocessor behavior, section/object layout, control transfer encoding, memory addressing, prefix/size selection.
- Section/segment declarations split output state and make relocation, symbol visibility, or object-format behavior part of the test.

## Dependencies
- Depends on NASM parser, preprocessor, expression evaluator, instruction encoder, and selected output-format backend.
- Paired descriptor in this work item: `sources/nasm/travis/test/masmdisp.json`.
- Uses the MASM compatibility package through `%use masm`.

## Integration Points
- Integrated as an input fixture consumed by the NASM Travis test runner described by adjacent JSON descriptors.
- The source validates assembler behavior through generated binary/object/stderr artifacts rather than by executing the generated code.

## Risks
- Risk concentrates in operand-size/address-size inference and warning/error expectations, because small parser or encoder changes can alter bytes or diagnostics.
- Golden-output sensitivity is high: optimization, encoding, relocation, or diagnostic wording changes can fail the paired test.

## Test/Build Signals
- Build signal comes from assembling this file with paired descriptor `sources/nasm/travis/test/masmdisp.json` and comparing declared outputs.
- Important outputs include instruction bytes, object records or relocations, section offsets, and stderr warnings/errors where applicable.
