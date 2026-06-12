# Research: sources/nasm/travis/test/clzero.asm

## Purpose
This assembly fixture exercises CLZERO instruction acceptance and rejection cases. The paired manifest describes it as: Test CLZERO instruction (ax/eax/rax); Test unsupported CLZERO instruction.

## Important APIs/Data Structures
- Assembler mode/data declarations: bits `16`, `32`, `64`; sections none observed; data directives none observed.
- Preprocessor surface: directives `%ifdef`, `%endif`; macro definitions none observed; include dependencies none observed.
- Instruction or macro-call surface includes: `clzero`.
- Labels/symbols observed: none observed.

## Control Flow
- Preprocessor control flow is explicit through `%ifdef`, `%endif`, so the fixture validates conditional or repeated expansion before assembly.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/clzero.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.
- CPU/address-size context is constrained by `BITS` declarations: `16`, `32`, `64`.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/clzero.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- preprocessor ordering changes can alter emitted code or diagnostics.
- instruction table changes can regress accepted operands or opcode bytes.
- diagnostic text and warning class behavior are part of the expected output.

## Test/Build Signals
- Embedded `Testname` metadata: none embedded.
- Source size: 26 lines, 21 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/clzero.json: id=clzero, format=bin, option=-Ox; sources/nasm/travis/test/clzero.json: id=None, format=None, option=-Ox -DERROR.
