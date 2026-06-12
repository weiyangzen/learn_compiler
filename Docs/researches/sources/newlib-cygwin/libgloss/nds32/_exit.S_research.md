# Research: sources/newlib-cygwin/libgloss/nds32/_exit.S

## Purpose
This nds32 assembly file contributes low-level board-support code for `_exit.S`, exporting `_exit`, `.L_infinite_loop`.

## Important APIs/Data Structures
Important symbols: `_exit`, `.L_infinite_loop`. Macros/constants: none visible in this file. Weak symbols: none visible in this file.

## Control Flow
Control flow is defined by the exported assembly labels and branch/call instructions visible in the file.

## Dependencies
It includes `vh.h`, `../syscall.h` and uses assembler/linker symbols named directly in the file.

## Integration Points
It is assembled into the nds32 libgloss startup/syscall support selected by the architecture build rules.

## Risks
Because this is ABI-level assembly, register conventions, stack layout, linker symbols, and simulator instruction semantics must match the target exactly.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that NDS32 `Makefile.inc` includes this in `libgloss.a` or installs it as CRT support, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
