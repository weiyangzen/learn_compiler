# Research: sources/newlib-cygwin/libgloss/nds32/crt0.S

## Purpose
This nds32 startup fragment initializes target runtime state before C code runs.

## Important APIs/Data Structures
Important symbols: `_start`, `.L_init_gp`, `.L_init_itb`, `.L_init_sp`, `.L_init_fpu`, `.L_pre_c_init`, `.L_zero_out_bss`, `.Lword_clear`, `.L_post_c_init`, `.L_arg_init`, `.L_clean_reg`, `.L_call_main`, plus 2 more. Macros/constants: none visible in this file. Weak symbols: `_SDA_BASE_`, `_ITB_BASE_`, `_arg_init`, `__pre_c_init`, `__post_c_init`, `_call_exit`.

## Control Flow
The entry path initializes global/static-base state, optional argument hooks, data/BSS runtime state, constructor paths, `main`, and optional exit handling for NDS32.

## Dependencies
It depends on NDS32 ABI registers, weak hooks such as `_arg_init`, `__pre_c_init`, `__post_c_init`, `_call_exit`, and linker-provided section symbols.

## Integration Points
It is assembled into the nds32 libgloss startup/syscall support selected by the architecture build rules.

## Risks
Because this is ABI-level assembly, register conventions, stack layout, linker symbols, and simulator instruction semantics must match the target exactly.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that NDS32 `Makefile.inc` includes this in `libgloss.a` or installs it as CRT support, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
