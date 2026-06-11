# Research: sources/llvm-project/llvm/test/tools/llvm-dwp/X86/cu_and_tu_info_section_v5.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwp/X86/cu_and_tu_info_section_v5.s`
Purpose: verifies `llvm-dwp` can locate both type and compile units when v5 stores them in the same `.debug_info.dwo`. Important bits: sequential `DW_UT_split_type` and `DW_UT_split_compile` headers plus a shared `.debug_abbrev.dwo`. Dependencies/integration: assembled with `-split-dwarf-file`, packed with `llvm-dwp`, inspected via `llvm-dwarfdump -debug-info -debug-tu-index`. Risks/study notes: stresses unit iteration logic more than DIE semantics.
