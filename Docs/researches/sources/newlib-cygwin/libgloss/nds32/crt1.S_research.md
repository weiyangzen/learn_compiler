# Research: sources/newlib-cygwin/libgloss/nds32/crt1.S

## Purpose
This nds32 assembly file contributes low-level board-support code for `crt1.S`, exporting `_start`, `.L_init_gp`, `.L_init_itb`, `.L_init_sp`, `.L_init_fpu`, `.L_pre_c_init`, `.L_zero_out_bss`, `.Lword_clear`, `.L_cpp_init`, `.L_post_c_init`, `.L_arg_init`, `.L_clean_reg`, plus 3 more.

## Important APIs/Data Structures
Important symbols: `_start`, `.L_init_gp`, `.L_init_itb`, `.L_init_sp`, `.L_init_fpu`, `.L_pre_c_init`, `.L_zero_out_bss`, `.Lword_clear`, `.L_cpp_init`, `.L_post_c_init`, `.L_arg_init`, `.L_clean_reg`, plus 3 more. Macros/constants: none visible in this file. Weak symbols: `_SDA_BASE_`, `_ITB_BASE_`, `_arg_init`, `__pre_c_init`, `__post_c_init`, `_call_exit`.

## Control Flow
Control flow is defined by the exported assembly labels and branch/call instructions visible in the file.

## Dependencies
It includes `syscall_extra.h` and uses assembler/linker symbols named directly in the file.

## Integration Points
It is assembled into the nds32 libgloss startup/syscall support selected by the architecture build rules.

## Risks
Because this is ABI-level assembly, register conventions, stack layout, linker symbols, and simulator instruction semantics must match the target exactly.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that NDS32 `Makefile.inc` includes this in `libgloss.a` or installs it as CRT support, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
