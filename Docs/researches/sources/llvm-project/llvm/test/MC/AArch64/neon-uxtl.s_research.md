# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-uxtl.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-uxtl.s`
Purpose: positive MC test for AArch64 NEON aliases `uxtl`/`uxtl2`, verifying the assembler accepts documented syntax and lowers it to `ushll`/`ushll2` with `#0`.
Important symbols/configuration: `-triple=aarch64-none-linux-gnu`, `-mattr=+neon`, `-show-encoding`; key aliases are `uxtl v0.*` and `uxtl2 v0.*`.
Dependencies/integration: depends on LLVM AArch64 alias parsing, encoding tables, and FileCheck byte-exact encodings.
Risks/study notes: this only covers the zero-shift alias form and selected lane widths; regressions in alias printing/parsing could pass other tests but fail here.
