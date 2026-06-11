# Research: sources/llvm-project/llvm/tools/llvm-reduce/DeltaManager.h

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/DeltaManager.h`
- Purpose: declares the public scheduling API for delta reduction passes.
- Key symbols/config: `printDeltaPasses(raw_ostream&)` and `runDeltaPasses(TestRunner&, int)`.
- Integration, risks, study notes: intentionally small; the real scheduling policy lives in the `.cpp`, so this is primarily a dependency boundary.
