# Research: sources/llvm-project/llvm/test/MC/AArch64/reloc-directive-err.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/reloc-directive-err.s`
Purpose: negative test for unknown relocation names in `.reloc`.
Important symbols/configuration: text-mode assembly should print `.reloc` verbatim, object emission should fail on `R_INVALID`.
Dependencies/integration: checks both parser preservation and object-writer validation paths.
Risks/study notes: diagnostic column accuracy matters; this distinguishes syntax acceptance from semantic relocation-name lookup.
