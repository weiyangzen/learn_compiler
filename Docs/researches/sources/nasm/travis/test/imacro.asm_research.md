# Research: sources/nasm/travis/test/imacro.asm

## Purpose
This assembly fixture exercises case-insensitive macro definitions. The paired manifest describes it as: Test imacro directive.

## Important APIs/Data Structures
- Assembler mode/data declarations: bits none observed; sections none observed; data directives none observed.
- Preprocessor surface: directives `%imacro`, `%endmacro`; macro definitions `Zero`; include dependencies none observed.
- Instruction or macro-call surface includes: `xor`, `zero`.
- Labels/symbols observed: none observed.

## Control Flow
- Control flow is mostly macro expansion: macro bodies emit data or instructions that the assembler must encode after substitution.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/imacro.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/imacro.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- preprocessor ordering changes can alter emitted code or diagnostics.

## Test/Build Signals
- Embedded `Testname` metadata: none embedded.
- Source size: 6 lines, 5 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/imacro.json: id=imacro, format=bin, option=<none>.
