# Research: sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/csky-mapping-symbol.s

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/csky-mapping-symbol.s`
- Purpose: CSKY mapping-symbol suppression test.
- Important symbols/config: `llvm-nm --special-syms` must show `$d` and `$t`; `llvm-symbolizer` at `0`, `4`, `0xc` should still return `foo`.
- Dependencies/integration: same symtab filtering path as other mapping-symbol tests, but for a different target backend.
- Risks/study notes: useful for checking that target-specific mapping prefixes are not hardcoded only for ARM/AArch64.
