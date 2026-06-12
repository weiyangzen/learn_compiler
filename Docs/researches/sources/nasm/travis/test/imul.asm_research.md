# Research: sources/nasm/travis/test/imul.asm

## Purpose
This assembly fixture exercises IMUL encoding and warning policy. The paired manifest describes it as: Test warnings on imul operation (nowarn); Test warnings on imul operation (warn).

## Important APIs/Data Structures
- Assembler mode/data declarations: bits none observed; sections none observed; data directives none observed.
- Preprocessor surface: directives `%macro`, `%undef`, `%if`, `%define`, `%elif`, `%endif`, `%endmacro`, `%ifdef`; macro definitions `test`; include dependencies none observed.
- Instruction or macro-call surface includes: `imul`, `test`.
- Labels/symbols observed: none observed.

## Control Flow
- Preprocessor control flow is explicit through `%if`, `%elif`, `%endif`, `%ifdef`, so the fixture validates conditional or repeated expansion before assembly.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/imul.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/imul.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- preprocessor ordering changes can alter emitted code or diagnostics.
- instruction table changes can regress accepted operands or opcode bytes.

## Test/Build Signals
- Embedded `Testname` metadata: none embedded.
- Source size: 114 lines, 103 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/imul.json: id=imul, format=bin, option=<none>; sources/nasm/travis/test/imul.json: id=None, format=None, option=-DWARN.
