# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v5-tu-index.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwp-v5-tu-index.s`
Purpose: positive parser/dumper test for standard DWARFv5 `.debug_tu_index`. The single-row matrix covers `INFO`, `ABBREV`, `LINE`, and `STR_OFFSETS`; the check also suppresses any spurious “could not find unit with signature” noise. Dependency is TU index support under the standard v5 schema. Study note: small but important distinction from pre-v5 TU index format.
