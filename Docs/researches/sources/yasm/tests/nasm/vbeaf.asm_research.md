# Research: sources/yasm/tests/nasm/vbeaf.asm

## Purpose
Large real-world NASM compatibility fixture for VBE/AF graphics wrapper code.

## Important APIs/Data Structures
Important source-level constructs include directives `extern`, `bits`, `absolute`, `section`, `global`, labels `AF_MODE_INFO`, `AF_MODE_INFO_size`, `AF_DRIVER`, `AF_DRIVER_size`, `FAF_KEYBOARD_DATA`, `FAF_KEYBOARD_DATA_size`, `_LoadGraphicsDriver`, `.errorfree`, `.error`, `.done`, `_InitGraphics`, `.argv0copy`, instruction/data mnemonics `afHaveMultiBuffer`, `afHaveVirtualScroll`, `afHaveBankedBuffer`, `afHaveLinearBuffer`, `afHaveAccel2D`, `afHaveDualBuffers`, `afHaveHWCursor`, `afHave8BitDAC`, `afNonVGAMode`, `afHaveDoubleScan`, `afHaveInterlaced`, `afHaveTripleBuffer`, externs `_AllocMem`, `_AllocSelector`, `_FreeSelector`, `_GetPhysicalMapping`, `_FreePhysicalMapping`, `_LockArea`, `_OpenFile`, `_CloseFile`, and globals `_LoadGraphicsDriver`, `_InitGraphics`, `_ExitGraphics`, `_FindGraphicsMode`, `_SetGraphicsMode`, `_UnsetGraphicsMode`, `_CopyToScreen`, `_DispatchCall`. These are not callable APIs; they are the assembler input surface under test.

## Control Flow
Assembly proceeds linearly through 710 non-comment/nonblank source lines. The file changes assembler state through directives, defines symbols as it encounters labels or `equ` statements, emits instructions/data/reservations, and relies on later assembler passes to resolve forward references and size-sensitive expressions.

## Dependencies
Depends on Yasm's NASM parser, x86 architecture backend where instructions are present, expression evaluator, symbol table, section manager, selected object format, and the `out_test.sh` plus `test_hd` regression harness.

## Integration Points
Integrates as a fixture in the NASM test suite: the harness pipes this file to `./yasm`, captures diagnostics, converts object output to hex, and compares both against neighboring expected files.

## Risks
Compatibility risks center on NASM syntax edge cases, pass convergence, address-size or operand-size inference, relocation classification, and stable diagnostic wording. Changes outside this file can alter expected bytes or warnings even though the fixture itself is static.

## Test/Build Signals
Primary signal is a passing `out_test.sh` comparison for this case: expected assembler status, `.errwarn` diagnostics when present, and `.hex` output generated through `test_hd`.
