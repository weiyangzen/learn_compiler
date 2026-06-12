# Research: sources/nasm/travis/test/obj.asm

## Purpose
Exercises OMF/OBJ-oriented segments, groups, absolute segments, common data, extern/global/public symbols, and mixed code/data declarations.

## Important APIs/Data Structures
- Assembly entry surface: NASM source file with 87 line(s) and no host-language functions.
- Mode/layout directives: `bits 16`, `common _commvar 2`, `group mygroup mybss mydata`, `group mygroup2 mycode mycode2`, `segment mycode private`, `segment mycode2 private`, `segment mybss private`, `segment mydata private`.
- Preprocessor/macros/conditionals: macros none visible; conditionals none visible; directive tokens `bits`, `global`, `common`, `extern`, `group`, `segment`, `dw`, `dd`, `dq`, `resw`.
- Instruction/data vocabulary starts with `push`, `mov`, `word`, `ds`, `call`, `ax`, `bp`, `retf`, `pop`, `jmp`.
- Labels/symbols visible near the front of the file: `_function`, `inc`, `dec`, `pop`, `.printf`, `.printfd`, `.printfq`, `trampoline`, `_bsssym`, `_selfptr`, `_selfptr2`.

## Control Flow
- NASM processes the file top to bottom: directives establish mode/sections or macro state, then instruction/data lines emit bytes, relocations, warnings, or errors.
- Coverage themes inferred from the visible source are section/object layout, control transfer encoding, SIMD/vector encoding, memory addressing, prefix/size selection.
- Section/segment declarations split output state and make relocation, symbol visibility, or object-format behavior part of the test.

## Dependencies
- Depends on NASM parser, preprocessor, expression evaluator, instruction encoder, and selected output-format backend.
- Paired descriptor in this work item: `sources/nasm/travis/test/obj.json`.

## Integration Points
- Integrated as an input fixture consumed by the NASM Travis test runner described by adjacent JSON descriptors.
- The source validates assembler behavior through generated binary/object/stderr artifacts rather than by executing the generated code.

## Risks
- Risk concentrates in operand-size/address-size inference and warning/error expectations, because small parser or encoder changes can alter bytes or diagnostics.
- Golden-output sensitivity is high: optimization, encoding, relocation, or diagnostic wording changes can fail the paired test.

## Test/Build Signals
- Build signal comes from assembling this file with paired descriptor `sources/nasm/travis/test/obj.json` and comparing declared outputs.
- Important outputs include instruction bytes, object records or relocations, section offsets, and stderr warnings/errors where applicable.
