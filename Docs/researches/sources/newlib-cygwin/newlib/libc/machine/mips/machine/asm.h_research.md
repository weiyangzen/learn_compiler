# Research: sources/newlib-cygwin/newlib/libc/machine/mips/machine/asm.h

## Purpose

`asm.h` provides MIPS assembly helper macros for ABI-specific register sizes, pointer operations, section selection, and function entry declarations.

## Important APIs and Data Structures

Important macros include `SZREG`, `REG_S`, `REG_L`, `SZARG`, `NARGSAVE`, `ALSZ`, `SZPTR`, `PTR_S`, `PTR_L`, `PTR_ADDU`, `PTR_SUBU`, `LEAF`, `NESTED`, `AENT`, and section macros such as `_TEXT_SECTION_NAMED`. These encode ABI differences for O32, O32 on 64-bit registers, O64, N32, and N64.

## Control Flow

There is no runtime flow. The preprocessor chooses ABI constants from `_MIPS_SIM` and `__mips64`, then assembly sources use the resulting macros to declare functions and emit correct loads, stores, stack layout, and sections.

## Dependencies

The header depends on compiler-provided MIPS ABI macros and assembler support for directives such as `.ent`, `.aent`, `.pushsection`, `.balign`, `.word`, and `.dword`.

## Integration Points

MIPS assembly routines such as `memcpy.S`, `memset.S`, and `strcmp.S` include this header in libc builds. It is the shared contract that keeps handwritten assembly portable across MIPS multilib ABIs.

## Risks

Incorrect ABI selection changes register save sizes and pointer loads, which can corrupt stack frames or pointers. The explicit `#error Unknown ABI` is an important build-time guard.

## Test and Build Signals

Build signals are successful assembly for every configured MIPS ABI. Tests should inspect generated objects for expected pointer width and run libc memory/string tests under O32, N32, and N64 variants.
