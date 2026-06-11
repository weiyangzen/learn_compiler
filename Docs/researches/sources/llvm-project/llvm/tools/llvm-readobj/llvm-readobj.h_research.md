# Research: sources/llvm-project/llvm/tools/llvm-readobj/llvm-readobj.h

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-readobj/llvm-readobj.h`
- Purpose: shared small header for `llvm-readobj` globals and helpers.
- Key symbols/config: `reportError`, `reportWarning`, `unwrapOrError`, exported `opts` globals, and enum-entry macros used to build printer lookup tables.
- Integration, risks, study notes: widely included by dumper implementations. `unwrapOrError` exits on failure, so callers trade recoverability for concise code.
