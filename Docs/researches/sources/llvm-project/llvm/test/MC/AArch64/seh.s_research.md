# Research: sources/llvm-project/llvm/test/MC/AArch64/seh.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/seh.s`
Purpose: baseline SEH directive integration test for AArch64 Windows, including classic saves plus SVE-specific unwind directives and handler records.
Important symbols/configuration: `.arch_extension sve`; functions `func`, `customfunc`, `smallFunc`, `handlerFunc`; uses `.seh_save_any_reg*`, `.seh_allocz`, `.seh_save_zreg`, `.seh_save_preg`, handler directives, and custom frame opcodes.
Dependencies/integration: validates text-to-asm round-trip, section creation (`.xdata`, `.pdata`), relocations to `__C_specific_handler`, and unwind bytecode decoding.
Risks/study notes: `smallFunc` and `handlerFunc` show that `.seh_proc` alone does not force pdata/xdata generation.
