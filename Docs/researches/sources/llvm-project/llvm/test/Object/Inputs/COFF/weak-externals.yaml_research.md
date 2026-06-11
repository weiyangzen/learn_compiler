# Research: sources/llvm-project/llvm/test/Object/Inputs/COFF/weak-externals.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/Inputs/COFF/weak-externals.yaml`
Purpose: fixture for COFF weak externals on ARMNT. Important symbols are `Function` with `IMAGE_SYM_CLASS_WEAK_EXTERNAL` plus `WeakExternal.TagIndex: 9` and `Characteristics: IMAGE_WEAK_EXTERN_SEARCH_LIBRARY`, and the fallback symbol `.weak.Function.default` using section number `-1`. Study note: the main ABI point is symbol-table encoding of weak-external indirection rather than section content.
