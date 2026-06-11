# Research: sources/llvm-project/llvm/tools/llvm-ar/llvm-ar.cpp

Source group: `group-007198-46a883e3b5a9`
Grouped report: `Docs/researches/groups/group-007198-46a883e3b5a9_research.md`

## `sources/llvm-project/llvm/tools/llvm-ar/llvm-ar.cpp`
Purpose: implementation of `llvm-ar`, `ranlib`, `lib`, and `dlltool` dispatch, plus MRI-script support and archive read/write operations. Important symbols: global option state (`Options`, `Members`, `Thin`, `Symtab`, `BitMode`, `FormatType`), parsers (`parseCommandLine`, `runMRIScript`, `ar_main`, `ranlib_main`), archive mutation helpers (`computeNewArchiveMembers`, `performWriteOperation`, `createSymbolTable`), and path/bitness logic for AIX/thin archives. Dependencies: `llvm::object` archive APIs, archive writer, symbolic-file inspection, driver entrypoints for `dlltool`/`lib`, response-file tokenization, and target initialization. Integration role: this is LLVM’s archive librarian and symbol-table updater, bridging CLI semantics to `Archive`/`writeArchive` with platform-specific handling. Risks/study notes: state is highly global and process-wide; thin-archive path rewriting and AIX bit-mode filtering are subtle; `Members` is destructively edited during matching, so command behavior depends on iteration order; MRI mode bypasses normal CLI constraints and builds a separate creation pipeline.
