# Research: sources/llvm-project/llvm/lib/Transforms/IPO/Internalize.cpp

Source group: `group-006648-39973d51f6db`
Grouped report: `Docs/researches/groups/group-006648-39973d51f6db_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/Internalize.cpp`
- Purpose: internalizes externally linked globals/functions/aliases when a preservation policy says they are safe to hide, typically in LTO/linker-informed pipelines.
- Preservation policy combines hardcoded rules in `shouldPreserveGV()` with a callback `MustPreserveGV`; default construction uses `PreserveAPIList`, which loads glob patterns from `internalize-public-api-file` and `internalize-public-api-list`.
- Comdat-aware logic is important: `checkComdat()` records comdat size/external visibility, and `maybeInternalize()` either drops singleton comdats, converts multi-member comdats to `NoDeduplicate` on non-Wasm targets, or skips internalization if any member must stay external.
- `internalizeModule()` also preserves `llvm.used`, `llvm.compiler.used`, ctor/dtor anchors, stack protector symbols, GPU RPC entrypoints, and anything gathered by `collectUsedGlobalVariables()`.
- Integration role: new-PM `InternalizePass::run()` is a straightforward module transform returning `none()` on change.
- Risks/study notes: correctness depends on preservation inputs being complete. The pass intentionally assumes linker/global knowledge it would not have in normal compilation; missing a preserve pattern can silently change linkage and break external references.
