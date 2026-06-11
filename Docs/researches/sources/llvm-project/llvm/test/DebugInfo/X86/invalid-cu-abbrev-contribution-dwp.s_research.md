# Research: sources/llvm-project/llvm/test/DebugInfo/X86/invalid-cu-abbrev-contribution-dwp.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/invalid-cu-abbrev-contribution-dwp.s`
Purpose: warning test for package CUs whose `.debug_cu_index` omits the abbreviation column entirely. The `.debug_info.dwo` CU and `.debug_abbrev.dwo` content are valid on their own, but the index `Section count` is deliberately `1` instead of `2`. Dependency is DWP consistency checking between index schema and unit needs. Risk: package tools must degrade with warnings rather than crash when indexes are incomplete.
