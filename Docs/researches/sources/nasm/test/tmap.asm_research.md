# Research: sources/nasm/test/tmap.asm

## Purpose
Large real-world 32-bit assembly regression imported from Doom Legacy rendering code. It stresses section flag handling, extern/global macros, writable code sections, self-patching offsets, fixed-point arithmetic, and long label-heavy routines.

## Important APIs/Data Structures
Defines cextern/cglobal macros, many extern symbols, CODE_SEG mapping, exported routines FixedMul, FixedDiv2, ASM_PatchRowBytes, R_DrawColumn_8, R_DrawSkyColumn_8, R_DrawTranslucentColumn_8, R_DrawShadeColumn_8, R_DrawSpan_8, R_DrawSpan_8_old, and rasterize_segment_tex. It also defines raster struct offsets such as MINX/MAXX/TX1/TY1.

## Control Flow
The file declares data, switches to CODE_SEG write sections, emits callable routines with loops over pixels/spans, and uses labels p1..q8 for runtime patching by ASM_PatchRowBytes.

## Dependencies
Depends on 32-bit x86 encoding, ELF section flag semantics under -DLINUX, and external C variables/functions from the Doom Legacy renderer.

## Integration Points
Acts as a regression for NASM output backends handling unusual section flags and legacy assembly accepted by older projects.

## Risks
Section attributes, self-modifying code labels, and nonlocal extern name mangling are fragile. Any parser cleanup that rejects old syntax can break this fixture.

## Test/Build Signals
Historical signal is successful assembly with nasm -f elf -DLINUX; object generation must not crash or corrupt section metadata.
