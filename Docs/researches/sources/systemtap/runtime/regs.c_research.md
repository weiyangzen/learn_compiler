# Research: sources/systemtap/runtime/regs.c

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/regs.c`
Provides architecture-sensitive register helpers and x86 argument-fetch logic layered on top of platform-specific `linux/regs.c` or `dyninst/regs.c`. Important symbols are `_stp_get_sp`, `__stp_sign_extend{8,16,32}`, `_stp_get_arg32_by_number`, `_stp_get_arg64_by_number`, and register-access macros like `EREG`, `RREG`, `user_mode`, `ERREG`. Its integration role is decoding call arguments and stack/register state for probes; risks are ABI sensitivity, reliance on exact calling conventions (`regparm`, x86-64 argument registers), and pointer-cast sign-extension helpers that assume expected integer layout.
