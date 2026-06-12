# Research: sources/nasm/travis/test/lar_lsl.asm

## Purpose
This assembly fixture exercises LAR/LSL macro-generated encoding coverage. The paired manifest describes it as: Test lar lsr with macros.

## Important APIs/Data Structures
- Assembler mode/data declarations: bits `16`, `32`, `64`; sections none observed; data directives none observed.
- Preprocessor surface: directives `%macro`, `%1`, `%endmacro`; macro definitions `m`; include dependencies none observed.
- Instruction or macro-call surface includes: `m`, `lar`, `lsl`.
- Labels/symbols observed: none observed.

## Control Flow
- Control flow is mostly macro expansion: macro bodies emit data or instructions that the assembler must encode after substitution.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/lar_lsl.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.
- CPU/address-size context is constrained by `BITS` declarations: `16`, `32`, `64`.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/lar_lsl.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- preprocessor ordering changes can alter emitted code or diagnostics.
- instruction table changes can regress accepted operands or opcode bytes.

## Test/Build Signals
- Embedded `Testname` metadata: none embedded.
- Source size: 122 lines, 56 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/lar_lsl.json: id=lar_lsl, format=bin, option=<none>.
