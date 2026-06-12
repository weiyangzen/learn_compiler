# Research: sources/nasm/travis/test/inc1.asm

## Purpose
This assembly fixture exercises first include layer for the include-file test. Leading comments state: This file is part of the include test. See inctest.asm for build instructions.

## Important APIs/Data Structures
- Assembler mode/data declarations: bits none observed; sections none observed; data directives none observed.
- Preprocessor surface: directives `%include`; macro definitions none observed; include dependencies `inc2.asm`.
- Instruction or macro-call surface includes: `message`.
- Labels/symbols observed: `message`.

## Control Flow
- The fixture is mostly linear: NASM parses declarations/instructions in order and emits the requested binary or object records.
- Included files contribute additional source text before final parsing, making include search path and nested expansion part of the behavior.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/inc2.asm`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.

## Integration Points
- Integrated indirectly as an include/helper fixture or standalone source in the listed subset.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- include path changes can alter or break expansion.

## Test/Build Signals
- Embedded `Testname` metadata: none embedded.
- Source size: 6 lines, 2 non-empty code/directive lines.
- No direct `.json` manifest with the same basename is listed; validate through the including or referencing fixture.
