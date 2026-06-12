# Research: sources/nasm/travis/test/floatb.asm

## Purpose
This assembly fixture exercises known floating-point regression cases. The paired manifest describes it as: Test of known floating-point bugs.

## Important APIs/Data Structures
- Assembler mode/data declarations: bits `64`; sections none observed; data directives `dd`, `dq`, `dt`, `dw`, `do`, `db`.
- Preprocessor surface: directives none observed; macro definitions none observed; include dependencies none observed.
- Instruction or macro-call surface includes: `dd`, `dq`, `dt`, `dw`, `do`, `db`.
- Labels/symbols observed: none observed.

## Control Flow
- The fixture is mostly linear: NASM parses declarations/instructions in order and emits the requested binary or object records.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/floatb.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.
- CPU/address-size context is constrained by `BITS` declarations: `64`.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/floatb.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- numeric parser or rounding changes can cause byte-level mismatches.

## Test/Build Signals
- Embedded `Testname` metadata: none embedded.
- Source size: 56 lines, 39 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/floatb.json: id=floatb, format=bin, option=-Ox.
