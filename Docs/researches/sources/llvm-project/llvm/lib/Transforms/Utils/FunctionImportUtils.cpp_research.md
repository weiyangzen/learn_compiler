# Research: sources/llvm-project/llvm/lib/Transforms/Utils/FunctionImportUtils.cpp

Source group: `group-006689-a5f6712949f7`
Grouped report: `Docs/researches/groups/group-006689-a5f6712949f7_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/FunctionImportUtils.cpp`
- Purpose: performs ThinLTO-era global processing for imported/exported symbols, especially local promotion, linkage rewriting, dso_local handling, and COMDAT renaming.
- Important symbols/configuration: `FunctionImportGlobalProcessing`, CLI flags `use-source-filename-for-promoted-locals`, external `AlwaysRenamePromotedLocals`, and `thinlto-move-symbols`; core methods include `shouldPromoteLocalToGlobal`, `getPromotedName`, `getLinkage`, `processGlobalForThinLTO`, and `renameModuleForThinLTO`.
- Dependencies: `ModuleSummaryIndex`, `GlobalValueSummary`, `SetVector`, `collectUsedGlobalVariables`, `TimeTraceScope`, plus LLVM linkage/visibility/COMDAT APIs.
- Integration role: sits in the ThinLTO import/export pipeline, converting IRMover-linked modules into correct post-import linkage state and ensuring promoted locals become globally unique.
- Risks/limits: correctness depends on index availability and summary fidelity; source-filename-based promotion requires globally unique source filenames; non-renamable locals are guarded in debug builds; appending linkage and weak/linkonce-any imports are intentionally constrained.
- Study notes: imported definitions often become `available_externally`; promoted locals get hidden visibility plus renamed COMDAT leaders; write-only/read-only global summaries can trigger `"thinlto-internalize"` and even initializer nulling to suppress artificial reference promotion.
