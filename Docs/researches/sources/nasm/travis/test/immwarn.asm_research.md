# Research: sources/nasm/travis/test/immwarn.asm

## Purpose
This assembly fixture exercises immediate operand warning policy. The paired manifest describes it as: Test warns on immediate operands (-O0, warn); Test warns on immediate operands (-O0, nowarn); Test warns on immediate operands (-Ox, warn); Test warns on immediate operands (-Ox, nowarn).

## Important APIs/Data Structures
- Assembler mode/data declarations: bits `16`, `32`, `64`; sections none observed; data directives none observed.
- Preprocessor surface: directives `%ifndef`, `%define`, `%endif`, `%if`; macro definitions none observed; include dependencies none observed.
- Instruction or macro-call surface includes: `push`, `add`, `mov`.
- Labels/symbols observed: none observed.

## Control Flow
- Preprocessor control flow is explicit through `%ifndef`, `%endif`, `%if`, so the fixture validates conditional or repeated expansion before assembly.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/immwarn.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.
- CPU/address-size context is constrained by `BITS` declarations: `16`, `32`, `64`.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/immwarn.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- preprocessor ordering changes can alter emitted code or diagnostics.

## Test/Build Signals
- Embedded `Testname` metadata: Testname=onowarn; Arguments=-Ox -DOPT=1 -DWARN=0 -fbin -oimmwarn.bin; Files=stdout stderr immwarn.bin; Testname=owarn; Arguments=-Ox -DOPT=1 -DWARN=1 -fbin -oimmwarn.bin; Files=stdout stderr immwarn.bin; Testname=nowarn; Arguments=-O0 -DOPT=0 -DWARN=0 -fbin -oimmwarn.bin; Files=stdout stderr immwarn.bin; Testname=warn; Arguments=-O0 -DOPT=1 -DWARN=1 -fbin -oimmwarn.bin; Files=stdout stderr immwarn.bin.
- Source size: 91 lines, 74 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/immwarn.json: id=immwarn, format=bin, option=-O0 -DOPT=1 -DWARN=1; sources/nasm/travis/test/immwarn.json: id=None, format=None, option=-O0 -DOPT=1 -DWARN=0; sources/nasm/travis/test/immwarn.json: id=None, format=None, option=-Ox -DOPT=1 -DWARN=1; sources/nasm/travis/test/immwarn.json: id=None, format=None, option=-Ox -DOPT=1 -DWARN=0.
