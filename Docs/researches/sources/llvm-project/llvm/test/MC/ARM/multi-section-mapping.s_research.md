# Research: sources/llvm-project/llvm/test/MC/ARM/multi-section-mapping.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/multi-section-mapping.s`
Purpose: checks mapping symbols are section-local and restored correctly across `.section`, `.pushsection`, `.popsection`, `.ident`, and ISA changes. Important symbols are `.wibble`, `.starts_thumb`, `.starts_data`, and expected mapping positions in `.text`. Integration role is mapping-symbol bookkeeping across section stack transitions; risk is stale per-section state leakage.
