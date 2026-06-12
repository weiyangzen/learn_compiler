# Research: sources/nasm/travis/test/lwp.asm

## Purpose
This assembly fixture exercises Lightweight Profiling instruction encodings. The paired manifest describes it as: Test LWP instructions.

## Important APIs/Data Structures
- Assembler mode/data declarations: bits `32`, `64`; sections none observed; data directives `db`.
- Preprocessor surface: directives `%define`, `%macro`, `%ifdef`, `%endif`, `%2`, `%endmacro`; macro definitions `testcase`; include dependencies none observed.
- Instruction or macro-call surface includes: `db`, `testcase`.
- Labels/symbols observed: none observed.

## Control Flow
- Preprocessor control flow is explicit through `%ifdef`, `%endif`, so the fixture validates conditional or repeated expansion before assembly.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/lwp.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.
- CPU/address-size context is constrained by `BITS` declarations: `32`, `64`.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/lwp.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- preprocessor ordering changes can alter emitted code or diagnostics.
- instruction table changes can regress accepted operands or opcode bytes.

## Test/Build Signals
- Embedded `Testname` metadata: none embedded.
- Source size: 213 lines, 205 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/lwp.json: id=lwp, format=bin, option=-Ox -DSRC.
