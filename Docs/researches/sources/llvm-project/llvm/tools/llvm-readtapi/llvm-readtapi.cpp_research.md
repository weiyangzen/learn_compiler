# Research: sources/llvm-project/llvm/tools/llvm-readtapi/llvm-readtapi.cpp

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-readtapi/llvm-readtapi.cpp`
- Purpose: main driver for reading, writing, comparing, merging, extracting, removing, and stubifying TAPI/interface files.
- Key symbols/config: generated `TapiOpts.inc` option table, `Context`/`StubOptions`/`CompareOptions`, `getInterfaceFile`, `handleCompareAction`, `handleWriteAction`, `handleMergeAction`, `handleSingleFileAction`, and directory-aware `stubifyDirectory`.
- Integration, risks, study notes: depends on TextAPI readers/writers, dylib reader, filesystem utilities, and `DiffEngine`. The stubify path performs destructive filesystem changes, Windows cannot `readlink`, and several error strings are manually assembled, so operational safety depends on careful CLI use.
