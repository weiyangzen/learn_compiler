# Research: sources/nasm/travis/test/invlpga.asm

## Purpose
This assembly fixture exercises INVLPGA instruction encoding. The paired manifest describes it as: Test invlpga instruction.

## Important APIs/Data Structures
- Assembler mode/data declarations: bits `32`, `64`; sections none observed; data directives none observed.
- Preprocessor surface: directives none observed; macro definitions none observed; include dependencies none observed.
- Instruction or macro-call surface includes: `invlpga`.
- Labels/symbols observed: none observed.

## Control Flow
- The fixture is mostly linear: NASM parses declarations/instructions in order and emits the requested binary or object records.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/invlpga.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.
- CPU/address-size context is constrained by `BITS` declarations: `32`, `64`.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/invlpga.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- instruction table changes can regress accepted operands or opcode bytes.

## Test/Build Signals
- Embedded `Testname` metadata: none embedded.
- Source size: 8 lines, 8 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/invlpga.json: id=invlpga, format=bin, option=-Ox.
