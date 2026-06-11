# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_cu_ranges.yaml

Source group: `group-007000-4a1756fcae66`
Grouped report: `Docs/researches/groups/group-007000-4a1756fcae66_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/verify_cu_ranges.yaml`
Purpose: regression that CU range verification still works when some child DIEs have no ranges while others do. Important symbols are a Mach-O CU with `DW_AT_ranges`, two rangeless subprograms (`no_range1`, `no_range2`), and two normal subprograms (`main`, `foo`) matching the CU ranges; integration is verifier containment logic on mixed child populations, and the risk is short-circuiting after children lacking ranges.
