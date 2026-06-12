# Research: sources/nasm/travis/test/iftoken.asm

## Purpose
This assembly fixture exercises `%iftoken` directive behavior. The paired manifest describes it as: Test iftoken directive.

## Important APIs/Data Structures
- Assembler mode/data declarations: bits none observed; sections none observed; data directives `db`.
- Preprocessor surface: directives `%define`, `%iftoken`, `%else`, `%endif`, `%ifempty`; macro definitions none observed; include dependencies none observed.
- Instruction or macro-call surface includes: `db`.
- Labels/symbols observed: none observed.

## Control Flow
- Preprocessor control flow is explicit through `%iftoken`, `%else`, `%endif`, `%ifempty`, so the fixture validates conditional or repeated expansion before assembly.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/iftoken.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/iftoken.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- preprocessor ordering changes can alter emitted code or diagnostics.

## Test/Build Signals
- Embedded `Testname` metadata: none embedded.
- Source size: 315 lines, 315 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/iftoken.json: id=iftoken, format=bin, option=<none>.
