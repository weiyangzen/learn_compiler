# Research: sources/llvm-project/llvm/test/MC/X86/PKU-32.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/PKU-32.s`
- Purpose: minimal 32-bit encoding test for Protection Keys User instructions `rdpkru` and `wrpkru`.
- Important symbols/configuration: `RUN` uses `llvm-mc` with `-triple i386-unknown-unknown`; expected encodings are fixed `0f 01 ee` and `0f 01 ef`.
- Integration role and risks: validates parser + encoder acceptance in 32-bit mode only. Coverage is intentionally tiny; it does not test diagnostics, feature gating, or disassembly.
