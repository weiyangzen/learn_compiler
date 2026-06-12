# Research: sources/nasm/travis/test/bcd.asm

## Purpose
This assembly fixture exercises packed BCD constants and `dt` numeric parsing. The paired manifest describes it as: Test BCD numbers.

## Important APIs/Data Structures
- Assembler mode/data declarations: bits none observed; sections none observed; data directives `dt`.
- Preprocessor surface: directives none observed; macro definitions none observed; include dependencies none observed.
- Instruction or macro-call surface includes: `dt`.
- Labels/symbols observed: none observed.

## Control Flow
- The fixture is mostly linear: NASM parses declarations/instructions in order and emits the requested binary or object records.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/bcd.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/bcd.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- numeric parser or rounding changes can cause byte-level mismatches.

## Test/Build Signals
- Embedded `Testname` metadata: Testname=optimized; Arguments=-Ox -fbin -obcd.bin; Files=stdout stderr bcd.bin.
- Source size: 23 lines, 20 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/bcd.json: id=bcd, format=bin, option=-Ox.
