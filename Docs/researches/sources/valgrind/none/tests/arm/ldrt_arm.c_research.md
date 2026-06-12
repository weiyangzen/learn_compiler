# Research: sources/valgrind/none/tests/arm/ldrt_arm.c

## Purpose
This ARM-mode companion to `ldrt.c` validates ARM encodings of unprivileged load/store instructions, especially post-indexed immediate and register-offset forms.

## Important APIs/Data Structures
The file defines many noinline wrappers for A1 and A2 forms of `ldrt`, `ldrbt`, `ldrht`, `ldrsht`, `ldrsbt`, `strbt`, `strht`, and `strt`. Each wrapper uses fixed ARM registers in inline assembly and returns or mutates `UInt`/byte-backed storage.

## Control Flow
`main()` initializes buffers and scalar words, invokes each A1/A2 helper, and prints actual results next to expected values. It covers positive and negative post-index updates, shifted register offsets, sign extension, and writes spanning byte/halfword/word data.

## Dependencies
The file depends on `<stdio.h>`, `<malloc.h>`, GCC ARM inline assembly, ARM-mode instruction encoding, and little-endian memory representation.

## Integration Points
`arm/Makefile.am` distributes `ldrt_arm.stdout.exp` and `ldrt_arm.vgtest`, includes `ldrt_arm` in `check_PROGRAMS`, and sets `ldrt_arm_CFLAGS = $(AM_CFLAGS) -g -mcpu=cortex-a8 -marm`.

## Risks
Using Thumb flags would invalidate this test because the file is explicitly ARM-mode. Expected constants rely on little-endian layout and exact post-index semantics. The repeated inline assembly has many fixed-register clobbers, so clobber lists must remain correct.

## Test/Build Signals
Success is deterministic `result is ... (should be ...)` stdout for all load/store forms. Build success with `-marm` confirms the assembler accepted ARM encodings.
