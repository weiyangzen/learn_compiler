# Research: sources/llvm-project/llvm/test/TableGen/ambiguous-composition.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/ambiguous-composition.td`
Register-info warning test for ambiguous composed subregister indices. It builds one case where apparent ambiguity is false (`FPR`/`VPR` hierarchy) and one where it is real (`GPR` hierarchy), checking that only the legitimate `subreg_l64 + subreg_l32` warning remains. This matters for correct subreg composition tables used by register allocators and subregister queries.
