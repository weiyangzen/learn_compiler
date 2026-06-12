# Research: sources/nasm/travis/test/insnlbl.asm

## Purpose
This assembly fixture exercises instruction names accepted as labels. The paired manifest describes it as: Test instruction as label.

## Important APIs/Data Structures
- Assembler mode/data declarations: bits none observed; sections none observed; data directives `do`, `dw`, `dq`.
- Preprocessor surface: directives none observed; macro definitions none observed; include dependencies none observed.
- Instruction or macro-call surface includes: `do`, `dw`, `add`, `sub`, `dq`.
- Labels/symbols observed: `do`, `add`, `sub`, `dq`.

## Control Flow
- The fixture is mostly linear: NASM parses declarations/instructions in order and emits the requested binary or object records.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/insnlbl.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/insnlbl.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- the fixture is small, so accidental edits may remove the exact edge case it was preserving.

## Test/Build Signals
- Embedded `Testname` metadata: none embedded.
- Source size: 10 lines, 5 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/insnlbl.json: id=insnlbl, format=bin, option=<none>.
