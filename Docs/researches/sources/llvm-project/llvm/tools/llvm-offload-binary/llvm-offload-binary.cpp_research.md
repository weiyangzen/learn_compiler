# Research: sources/llvm-project/llvm/tools/llvm-offload-binary/llvm-offload-binary.cpp

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-offload-binary/llvm-offload-binary.cpp`
- CLI utility for bundling multiple device images into LLVM’s offload binary container and extracting them back out. It supports both recursive extraction of nested offload binaries and archive creation from matched images.
- Important symbols: CLI opts `OutputFile`, `InputFile`, `DeviceImages`, `CreateArchive`; helpers `getImageArguments`, `writeFile`, `bundleImages`, `extractBinary`, `unbundleImages`; global `PackagerExecutable` for diagnostics.
- Dependencies: `llvm::object::OffloadBinary`, `ArchiveWriter`, `MemoryBuffer`, `FileOutputBuffer`, magic detection (`identify_magic`), archive writing, and path helpers. Image metadata is passed through string key/value pairs, with special handling for `file` and `kind`.
- Integration role: sits between frontends that emit device files and runtime/host embedding flows that need a single fat binary blob. Extraction logic also supports downstream inspection or reconstitution into static archives.
- Risks / study notes: repeated `file=` keys are flattened into comma-separated strings, so commas inside values would be ambiguous. Matching during extraction ignores `file` and compares other metadata literally; if multiple images match and `file` is given, only the last extracted image is written after a warning.
