# Research: sources/llvm-project/llvm/tools/llvm-cat/llvm-cat.cpp

Source group: `group-007198-46a883e3b5a9`
Grouped report: `Docs/researches/groups/group-007198-46a883e3b5a9_research.md`

## `sources/llvm-project/llvm/tools/llvm-cat/llvm-cat.cpp`
Purpose: concatenates multiple LLVM modules into a multi-module bitcode file, either by binary concatenation of existing bitcode blocks or by rewriting parsed IR modules. Important symbols: CLI opts `BinaryCat`, required `OutputFilename`, `InputFilenames`, and `main`’s two paths using `getBitcodeModuleList` vs `parseIRFile` + `BitcodeWriter`. Dependencies: bitcode reader/writer, IR reader, `MemoryBuffer`, `raw_fd_ostream`, and `ExitOnError`. Integration role: specialized test tool for consumers that expect multi-module bitcode streams. Risks/study notes: binary mode preserves and merges string tables manually via `copyStrtab`; text mode keeps parsed `Module`s alive until `writeStrtab()` because the writer does not own string-table backing storage.
