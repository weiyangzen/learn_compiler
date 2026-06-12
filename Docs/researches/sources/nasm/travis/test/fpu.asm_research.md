# Research: sources/nasm/travis/test/fpu.asm

## Purpose
This assembly fixture exercises relaxed x87 FPU instruction encodings. The paired manifest describes it as: Test relaxed encodings for FPU instructions.

## Important APIs/Data Structures
- Assembler mode/data declarations: bits none observed; sections none observed; data directives none observed.
- Preprocessor surface: directives `%define`; macro definitions none observed; include dependencies none observed.
- Instruction or macro-call surface includes: `fcom`, `fcomp`, `fucom`, `fucomp`, `fld`, `fst`, `fstp`, `fxch`, `ffree`, `ffreep`, `fadd`, `faddp`, `fmul`, `fmulp`, `fsubr`, `fsubrp`, `fsub`, `fsubp`, and 16 more.
- Labels/symbols observed: none observed.

## Control Flow
- The fixture is mostly linear: NASM parses declarations/instructions in order and emits the requested binary or object records.

## Dependencies
- Direct listed manifest or source dependencies: `sources/nasm/travis/test/fpu.json`.
- Depends on NASM front-end parsing, preprocessor expansion, expression evaluation, instruction matching, and the selected output backend.

## Integration Points
- Integrated into the Travis suite by `sources/nasm/travis/test/fpu.json`, which supplies format/options/expected outputs.
- Its observable contract is the bytes, object records, diagnostics, or generated text compared by the test harness.

## Risks
- instruction table changes can regress accepted operands or opcode bytes.

## Test/Build Signals
- Embedded `Testname` metadata: none embedded.
- Source size: 125 lines, 55 non-empty code/directive lines.
- Manifest run entries: sources/nasm/travis/test/fpu.json: id=fpu, format=bin, option=<none>.
