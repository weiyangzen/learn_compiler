# Research: sources/nasm/travis/test/local.asm

## Purpose
This assembly fixture exercises `LOCAL` directive/macro scoping behavior. The paired manifest describes it as: Test local directive.

## Important APIs/Data Structures
- Assembler mode/data declarations: bits `32`; sections none observed; data directives none observed.
- Preprocessor surface: directives `%push`, `%define`, `%stacksize`, `%local`, `%arg`; macro definitions none observed; include dependencies none observed.
- Instruction or macro-call surface includes: `mov`.
- Labels/symbols observed: none observed.

## Control Flow
- The fixture is mostly linear: NASM parses declarations/instructions in order and emits the requested binary or object records.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/local.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.
- CPU/address-size context is constrained by `BITS` declarations: `32`.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/local.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- the fixture is small, so accidental edits may remove the exact edge case it was preserving.

## Test/Build Signals
- Embedded `Testname` metadata: none embedded.
- Source size: 18 lines, 14 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/local.json: id=local, format=bin, option=<none>.
