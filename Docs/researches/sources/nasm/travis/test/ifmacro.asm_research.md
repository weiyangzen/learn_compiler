# Research: sources/nasm/travis/test/ifmacro.asm

## Purpose
This assembly fixture exercises `%ifmacro` query behavior. The paired manifest describes it as: Generate human readable text with bin.

## Important APIs/Data Structures
- Assembler mode/data declarations: bits none observed; sections none observed; data directives `db`.
- Preprocessor surface: directives `%define`, `%macro`, `%endmacro`, `%ifdef`, `%endif`, `%ifmacro`, `%ifndef`, `%ifnmacro`, `%if`, `%elifdef`, `%elifmacro`, `%elifndef`, `%elifnmacro`; macro definitions `dummy`; include dependencies none observed.
- Instruction or macro-call surface includes: `db`, `dummy`.
- Labels/symbols observed: none observed.

## Control Flow
- Preprocessor control flow is explicit through `%ifdef`, `%endif`, `%ifmacro`, `%ifndef`, `%ifnmacro`, `%if`, `%elifdef`, `%elifmacro`, `%elifndef`, `%elifnmacro`, so the fixture validates conditional or repeated expansion before assembly.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/ifmacro.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/ifmacro.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- preprocessor ordering changes can alter emitted code or diagnostics.

## Test/Build Signals
- Embedded `Testname` metadata: none embedded.
- Source size: 411 lines, 315 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/ifmacro.json: id=ifmacro, format=bin, option=<none>.
