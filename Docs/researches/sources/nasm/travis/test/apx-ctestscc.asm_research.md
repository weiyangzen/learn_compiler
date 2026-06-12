# Research: sources/nasm/travis/test/apx-ctestscc.asm

## Purpose
This fixture validates APX `CTESTscc` conditional test encodings. It covers condition variants `ctestb`, `ctestbe`, `ctestf`, `ctestl`, `ctestle`, `ctestnb`, `ctestnbe`, `ctestnl`, `ctestnle`, `ctestno`, `ctestns`, `ctestnz`, `ctesto`, `ctests`, `ctestt`, and `ctestz`.

## Important APIs/Data Structures
The local `%macro testcase 2` macro is the test API. In `SRC` mode it emits the instruction under test; in `BIN` mode it emits the expected bytes. The matrix rows cover register/memory test operands, immediate test operands, operand widths from byte to qword, APX extended memory bases like `[r26]`, and default flag-value modifiers `{dfv=}` plus explicit `{dfv=cf,zf,sf,of}`.

## Control Flow
After `bits 64`, the file iterates by condition-code section. Each condition repeats a consistent shape: memory/register forms for normal and extended registers, immediate forms for normal and extended memory bases, then the same groups with explicit default flag values.

## Dependencies
The file depends on NASM's APX instruction parser, default flag-value syntax, EVEX prefix encoding, operand-size resolution, and immediate-size selection. It has no external includes or labels.

## Integration Points
`apx-ctestscc.json` runs this fixture in source and byte-reference modes. It complements `apx-ccmpscc.asm`: both stress conditional APX flag-setting instructions with the same macro-based binary comparison pattern.

## Risks
The risk profile is dominated by copied condition sections and EVEX field differences. Immediate forms are especially sensitive because byte, word, dword, and qword operands share similar source text but require different opcodes and immediate widths. `{dfv=}` handling must also preserve the correct prefix bits.

## Test/Build Signals
The test passes only when the binary assembled from `-O0 -DSRC` matches the binary assembled from `-O0 -DBIN`. Any assembler diagnostic or mismatch is a direct signal on `CTESTscc` support.
