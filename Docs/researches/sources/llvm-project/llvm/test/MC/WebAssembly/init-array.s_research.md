# Research: sources/llvm-project/llvm/test/MC/WebAssembly/init-array.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/init-array.s`
Purpose: minimal `.init_array` test without labeled data symbols. Important symbols are `init1` and `init2`; `obj2yaml` checks only function symbols and `InitFunctions` ordering/default priority. Risk: narrow golden coverage means behavior outside linker metadata is untested here. Study note: unlike the labeled variant, there is no DATA section assertion because only init-function metadata matters.
