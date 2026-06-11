# Research: sources/llvm-project/llvm/tools/llvm-cgdata/llvm-cgdata.cpp

Source group: `group-007199-0f29a9105884`
Grouped report: `Docs/researches/groups/group-007199-0f29a9105884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cgdata/llvm-cgdata.cpp`
- Purpose: implements three `llvm-cgdata` actions: inspect indexed `.cgdata`, convert text/binary formats, and merge raw CodeGen data from binaries/archives.
- Important symbols/configuration: enums `CGDataFormat` and `CGDataAction`; generated opt table plumbing from `Opts.inc`; globals `OutputFilename`, `ShowCGDataVersion`, `SkipTrim`, `OutputFormat`, `InputFilenames`.
- Dependencies: uses `CodeGenDataReader`/`Writer`, object/archive readers, VFS, LLVM option parsing, and raw streams.
- Integration role: `parseArgs()` validates CLI shape and defaults; `convert_main()` reserializes indexed data; `merge_main()` recursively reads objects and archives, merges `OutlinedHashTreeRecord` and `StableFunctionMapRecord`, finalizes the function map, and writes text/binary output; `show_main()` prints lightweight summaries.
- Risks and study notes: unsupported binaries only emit an error message and return `false`, so merge failure is deferred to the caller; archive recursion is supported but Mach-O universal binaries are explicitly not; `OutputFilename` equality check prevents in-place overwrite, which matters because the tool reads all inputs before writing output.
