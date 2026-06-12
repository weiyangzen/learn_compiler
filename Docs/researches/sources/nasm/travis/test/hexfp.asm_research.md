# Research: sources/nasm/travis/test/hexfp.asm

## Purpose
This assembly fixture exercises hex floating-point regression coverage. The paired manifest describes it as: Test br3392399.

## Important APIs/Data Structures
- Assembler mode/data declarations: bits none observed; sections none observed; data directives none observed.
- Preprocessor surface: directives `%macro`, `%1`, `%endmacro`; macro definitions `fp`; include dependencies none observed.
- Instruction or macro-call surface includes: `fp`.
- Labels/symbols observed: none observed.

## Control Flow
- Control flow is mostly macro expansion: macro bodies emit data or instructions that the assembler must encode after substitution.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/hexfp.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/hexfp.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- preprocessor ordering changes can alter emitted code or diagnostics.
- numeric parser or rounding changes can cause byte-level mismatches.

## Test/Build Signals
- Embedded `Testname` metadata: none embedded.
- Source size: 25 lines, 20 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/hexfp.json: id=hexfp, format=bin, option=-Ox.
