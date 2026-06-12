# Research: sources/nasm/travis/test/gotoff64.asm

## Purpose
This assembly fixture exercises 64-bit GOT offset relocation expressions. The paired manifest describes it as: Test .got offsets; Test errors in .got offsets.

## Important APIs/Data Structures
- Assembler mode/data declarations: bits `64`; sections none observed; data directives none observed.
- Preprocessor surface: directives `%ifdef`, `%endif`; macro definitions none observed; include dependencies none observed.
- Instruction or macro-call surface includes: `mov`, `lea`.
- Labels/symbols observed: none observed.

## Control Flow
- Preprocessor control flow is explicit through `%ifdef`, `%endif`, so the fixture validates conditional or repeated expansion before assembly.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/gotoff64.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.
- CPU/address-size context is constrained by `BITS` declarations: `64`.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/gotoff64.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- preprocessor ordering changes can alter emitted code or diagnostics.
- object-format backend changes can alter symbols, relocations, or section metadata.
- diagnostic text and warning class behavior are part of the expected output.

## Test/Build Signals
- Embedded `Testname` metadata: none embedded.
- Source size: 22 lines, 18 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/gotoff64.json: id=gotoff64, format=elf64, option=<none>; sources/nasm/travis/test/gotoff64.json: id=None, format=None, option=-DERROR.
