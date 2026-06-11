# Research: sources/llvm-project/llvm/test/tools/llvm-dwp/Inputs/overflow/main_v4.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwp/Inputs/overflow/main_v4.s`
Purpose: normal-sized companion split-DWARF v4 object for overflow packing scenarios. Important bits: skeleton CU with `DW_AT_GNU_dwo_id`, DWO CU containing `main` and base type `int`, and pubnames/pubtypes sections. Dependencies/integration: meant to be packed together with oversized DWO inputs so combined offsets can overflow. Risks/study notes: simpler than the overflowed file; good baseline for v4 skeleton/DWO structure.
