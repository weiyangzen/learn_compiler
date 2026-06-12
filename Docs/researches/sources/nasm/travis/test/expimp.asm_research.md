# Research: sources/nasm/travis/test/expimp.asm

## Purpose
This assembly fixture exercises explicit versus implicit operand-size resolution. The paired manifest describes it as: Test of explicitly and implicitly sized operands (-O0); Test of explicitly and implicitly sized operands (-O1); Test of explicitly and implicitly sized operands (-Ox); Test of explicitly and implicitly sized operands (-O0 error).

## Important APIs/Data Structures
- Assembler mode/data declarations: bits `32`; sections none observed; data directives none observed.
- Preprocessor surface: directives `%ifdef`, `%endif`; macro definitions none observed; include dependencies none observed.
- Instruction or macro-call surface includes: `add`, `imul`, `start`, `jmp`, `forward`, `faraway`.
- Labels/symbols observed: `start`, `forward`, `faraway`.

## Control Flow
- Preprocessor control flow is explicit through `%ifdef`, `%endif`, so the fixture validates conditional or repeated expansion before assembly.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/expimp.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.
- CPU/address-size context is constrained by `BITS` declarations: `32`.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/expimp.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- preprocessor ordering changes can alter emitted code or diagnostics.
- diagnostic text and warning class behavior are part of the expected output.

## Test/Build Signals
- Embedded `Testname` metadata: Testname=O0; Arguments=-O0 -fbin -oexpimp.bin; Files=stdout stderr expimp.bin; Testname=O1; Arguments=-O1 -fbin -oexpimp.bin; Files=stdout stderr expimp.bin; Testname=Ox; Arguments=-Ox -fbin -oexpimp.bin; Files=stdout stderr expimp.bin; Testname=error-O0; Arguments=-O0 -fbin -oexpimp.bin -DERROR; Files=stdout stderr expimp.bin; Testname=error-Ox; Arguments=-Ox -fbin -oexpimp.bin -DERROR; Files=stdout stderr expimp.bin.
- Source size: 90 lines, 68 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/expimp.json: id=expimp, format=bin, option=-O0; sources/nasm/travis/test/expimp.json: id=None, format=None, option=-O1; sources/nasm/travis/test/expimp.json: id=None, format=None, option=-Ox -DERROR; sources/nasm/travis/test/expimp.json: id=None, format=None, option=-O0 -DERROR.
