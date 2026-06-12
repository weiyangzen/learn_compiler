# Research: sources/nasm/travis/test/floatize.asm

## Purpose
This assembly fixture exercises floating-point conversion macros/constants. The paired manifest describes it as: Test of floating-point (-Ox); Test of floating-point (-O0).

## Important APIs/Data Structures
- Assembler mode/data declarations: bits none observed; sections none observed; data directives `dw`, `dd`, `dq`.
- Preprocessor surface: directives `%assign`; macro definitions none observed; include dependencies none observed.
- Instruction or macro-call surface includes: `dw`, `dd`, `dq`.
- Labels/symbols observed: none observed.

## Control Flow
- The fixture is mostly linear: NASM parses declarations/instructions in order and emits the requested binary or object records.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/floatize.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/floatize.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- numeric parser or rounding changes can cause byte-level mismatches.

## Test/Build Signals
- Embedded `Testname` metadata: none embedded.
- Source size: 16 lines, 15 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/floatize.json: id=floatize, format=bin, option=-Ox; sources/nasm/travis/test/floatize.json: id=None, format=None, option=-O0.
