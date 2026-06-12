# Research: sources/newlib-cygwin/libgloss/mips/include/mips/asm.h

## Purpose
Assembly support header defining ABI-specific register sizes, pointer operations, stack alignment, section selection, and function/data declaration macros.

## Important APIs/data structures
Defines `SZREG`, `REG_S/L`, `SZARG`, `NARGSAVE`, `ALSZ`, `ALMASK`, `SZPTR`, `PTR_*`, `LA`, and `PTR` per MIPS ABI. For assembly, it defines section macros, `LEAF`/`NESTED`/weak variants, `AENT`, `END`, `EXPORT(S)`, `BSS`, and profiling `_MCOUNT`.

## Control flow
Preprocessor branches select ABI behavior for O32, O64, N32, or N64. Section macros choose `.reset`, `.boot`, or `.text` based on `_RESETCODE` and `_BOOTCODE`.

## Dependencies
Depends on `_MIPS_SIM` ABI macros and assembler preprocessing.

## Integration points
Included by nearly all MIPS assembly sources in this subset, giving them uniform symbol, frame, and section conventions.

## Risks
Incorrect ABI detection changes stack frame size and register save width. Function-section support is deliberately limited for reset/boot due to binutils branch issues.

## Test/build signals
Build all supported ABIs and inspect emitted symbol sizes/sections. Failures usually appear as assembler `Unknown ABI` errors or bad relocation/section layout.
