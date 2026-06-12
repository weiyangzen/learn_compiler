# Research: sources/nasm/travis/test/insertps.asm

## Purpose
This assembly fixture exercises INSERTPS instruction encoding. The paired manifest describes it as: Test insertps.

## Important APIs/Data Structures
- Assembler mode/data declarations: bits `64`; sections none observed; data directives none observed.
- Preprocessor surface: directives none observed; macro definitions none observed; include dependencies none observed.
- Instruction or macro-call surface includes: `insertps`.
- Labels/symbols observed: none observed.

## Control Flow
- The fixture is mostly linear: NASM parses declarations/instructions in order and emits the requested binary or object records.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/insertps.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.
- CPU/address-size context is constrained by `BITS` declarations: `64`.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/insertps.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- instruction table changes can regress accepted operands or opcode bytes.

## Test/Build Signals
- Embedded `Testname` metadata: none embedded.
- Source size: 10 lines, 9 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/insertps.json: id=insertps, format=bin, option=-Ox.
