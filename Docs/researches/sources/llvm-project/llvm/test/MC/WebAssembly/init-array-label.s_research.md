# Research: sources/llvm-project/llvm/test/MC/WebAssembly/init-array-label.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/init-array-label.s`
Purpose: object-layout test for `.init_array` data labels and synthesized init-function metadata. Important symbols are `init1`, `init2`, data labels `p_init1`/`p_init2`, and section `.init_array.42`; YAML checks show one merged data segment, DATA symbols with offsets/sizes inside that segment, and `InitFunctions` entries with priorities `42` and default `65535`. Risk: symbol and segment offsets are layout-coupled. Study note: plain `.init_array` entries become both data contents and separate `InitFunctions` records.
