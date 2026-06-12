# Research: sources/nasm/travis/test/tmap.asm

## Purpose
This is a large NASM regression fixture built from old Doom Legacy 32-bit software renderer assembly. Its local purpose in the Travis tests is not to exercise renderer correctness, but to stress NASM section handling: the header says the file abuses section flags in a way that broke NASM 0.98.37, and the paired JSON assembles it as ELF with `-DLINUX`.

## Important APIs/Data Structures
The exported assembly entry points are `FixedMul`, `FixedDiv2`, `ASM_PatchRowBytes`, `R_DrawColumn_8`, `R_DrawSkyColumn_8`, `R_DrawTranslucentColumn_8`, `R_DrawShadeColumn_8`, `R_DrawSpan_8`, `R_DrawSpan_8_old`, and `rasterize_segment_tex`. The `cextern` and `cglobal` macros abstract Linux versus prefixed C symbol naming, while `CODE_SEG` deliberately maps code into `.data` for the Linux path. Shared data symbols include `loopcount`, `pixelcount`, `tystep`, and the many self-patched labels such as `p1` through `pq` and `q1` through `q8`.

## Control Flow
The file starts with 32-bit mode and macro setup, declares external renderer globals, then alternates between `[SECTION .data]` and `[SECTION CODE_SEG write]` blocks. `ASM_PatchRowBytes` writes row-stride constants directly into instruction operands at the patch labels. The drawing routines compute destination pointers from global tables, derive texture fractions and counts, then branch through small/quad loops and cleanup labels. The final span and segment routines continue the same pattern with local loops over pixel spans and edge rasterization state.

## Dependencies
It depends on NASM's section directive parser, macro preprocessor, 32-bit x86 encoder, relocation handling for C external symbols, and writable-code section attributes. Runtime dependencies are external renderer globals such as `dc_x`, `dc_yl`, `ylookup`, `columnofs`, `dc_source`, `dc_colormap`, `ds_x1`, and `prastertab`.

## Integration Points
The paired `tmap.json` assembles this file as `elf` with `-Ox -DLINUX`, expecting `tmap.o` and stderr. In the wider NASM test suite this catches regressions in ELF section flag emission and symbol/relocation handling for unusual section declarations.

## Risks
The fixture relies on self-modifying instruction operands and code in a writable data-named section, so well-intended section normalization can break it. Because it is a large borrowed program, failures may be hard to reduce to a single directive. The Linux macro path changes both symbol spelling and section choice, so testing only the non-Linux branch would miss the intended regression.

## Test/Build Signals
A good signal is successful assembly to `tmap.o` with only expected stderr under `nasm -f elf -Ox -DLINUX`. Object inspection should show the unusual code section attributes preserved rather than rejected or silently normalized away.
