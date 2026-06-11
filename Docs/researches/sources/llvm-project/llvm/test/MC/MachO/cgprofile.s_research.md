# Research: sources/llvm-project/llvm/test/MC/MachO/cgprofile.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/cgprofile.s`
Purpose: tests `.cg_profile` section emission and decoded call-graph profile entries. Important symbols are `a`, `freq`, `late`, `late2`, and `L.local`; only resolvable/global-enough profiles survive into `__LLVM,__cg_profile`. Integration role: metadata emission test for profile-guided tooling, with risk around symbol indexing/order.
