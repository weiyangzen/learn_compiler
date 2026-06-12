# Research: sources/nasm/travis/test/imm64.asm

## Purpose
This assembly fixture exercises 64-bit immediate operand encoding. The paired manifest describes it as: Test imm64 operations (-Ox); Test imm64 operations (-O1); Test imm64 operations (-O0).

## Important APIs/Data Structures
- Assembler mode/data declarations: bits `64`; sections none observed; data directives none observed.
- Preprocessor surface: directives none observed; macro definitions none observed; include dependencies none observed.
- Instruction or macro-call surface includes: `mov`.
- Labels/symbols observed: none observed.

## Control Flow
- The fixture is mostly linear: NASM parses declarations/instructions in order and emits the requested binary or object records.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/imm64.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.
- CPU/address-size context is constrained by `BITS` declarations: `64`.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/imm64.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- the fixture is small, so accidental edits may remove the exact edge case it was preserving.

## Test/Build Signals
- Embedded `Testname` metadata: none embedded.
- Source size: 56 lines, 49 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/imm64.json: id=imm64, format=bin, option=-Ox; sources/nasm/travis/test/imm64.json: id=None, format=None, option=-O1; sources/nasm/travis/test/imm64.json: id=None, format=None, option=-O0.
