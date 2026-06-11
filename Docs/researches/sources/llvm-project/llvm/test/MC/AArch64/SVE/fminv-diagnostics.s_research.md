# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fminv-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fminv-diagnostics.s`
- Diagnostic test for `fminv`, the NaN-propagating reduction form.
- Rejects invalid result classes, bad predicates, and use after `movprfx`.
- Risk is shared with other reduction tests: the semantic shape is distinct from predicated vector arithmetic despite similar mnemonic family names.
