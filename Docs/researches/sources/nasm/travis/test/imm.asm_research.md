# Research: sources/nasm/travis/test/imm.asm

## Purpose
This assembly fixture exercises immediate operand encoding. The paired manifest describes it as: Test immediates.

## Important APIs/Data Structures
- Assembler mode/data declarations: bits `64`; sections none observed; data directives none observed.
- Preprocessor surface: directives `%ifnidn`, `%endif`; macro definitions none observed; include dependencies none observed.
- Instruction or macro-call surface includes: `mov`, `add`, `xor`.
- Labels/symbols observed: none observed.

## Control Flow
- Preprocessor control flow is explicit through `%ifnidn`, `%endif`, so the fixture validates conditional or repeated expansion before assembly.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/imm.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.
- CPU/address-size context is constrained by `BITS` declarations: `64`.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/imm.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- preprocessor ordering changes can alter emitted code or diagnostics.

## Test/Build Signals
- Embedded `Testname` metadata: none embedded.
- Source size: 26 lines, 23 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/imm.json: id=imm, format=elf64, option=-Ox.
