# Research: sources/llvm-project/llvm/tools/sanstats/sanstats.cpp

Source group: `group-007220-eb3ae5e955df`
Grouped report: `Docs/researches/groups/group-007220-eb3ae5e955df_research.md`

## `sources/llvm-project/llvm/tools/sanstats/sanstats.cpp`
- Purpose: dumps sanitizer statistics files produced by Clang’s `-fsanitize-stats` instrumentation.
- Important symbols: `KindFromData()` and `CountFromData()` unpack a pointer-sized encoded stat word using `kSanitizerStatKindBits`; `ReadLE()` does manual little-endian decoding; `ReadModule()` parses one module block and prints symbolized entries.
- File format assumptions: first byte is pointer size; each module block starts with a NUL-terminated filename, followed by repeated `(Addr, Data)` pointer-sized pairs terminated by `(0,0)`.
- Dependencies/integration: uses `llvm/Transforms/Utils/SanitizerStats.h` for stat kind constants, `LLVMSymbolizer` for file/line/function lookup, and `MemoryBuffer` for raw binary input. If the embedded module path does not exist, it retries using the stats file’s parent directory plus the recorded filename.
- Output behavior: subtracts 1 from the recorded return address before symbolization to recover the callsite, then prints `address file:line function stat-kind count`.
- Risks: parser is intentionally low-level and rejects short reads; it assumes little-endian encoding and pointer-size correctness from the file; unsupported stat kinds print `<unknown>`; section indices are again left undefined during symbolization.
- Study notes: trace `main()` -> `ReadModule()` to understand the on-disk ABI; the only semantic decoding beyond symbolization is the `Data` bit packing.
