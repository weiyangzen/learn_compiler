# Research: sources/llvm-project/llvm/tools/llvm-lto2/llvm-lto2.cpp

Source group: `group-007205-f658d4158197`
Grouped report: `Docs/researches/groups/group-007205-f658d4158197_research.md`

## `sources/llvm-project/llvm/tools/llvm-lto2/llvm-lto2.cpp`
- Purpose: test harness for the resolution-based LTO API, with subcommands for running LTO, dumping symtabs, and printing GUIDs.
- Important symbols/config: `run`, `dumpSymtab`, `usage`; extensive CLI for caches, pipelines, remarks, ThinLTO backends, DTLTO distributor/compiler, save-temps selection, symbol resolutions (`-r`), unified LTO mode, profile inputs, time tracing.
- Dependencies: `llvm::lto::LTO`, `ThinBackend` factories, `InputFile`, bitcode symbol table APIs, pass plugin loading, caching, profiling/time tracing, target codegen flags.
- Integration role: parses symbol-resolution strings into per-file/per-symbol `SymbolResolution` lists, constructs `lto::Config`, selects in-process/distributed/out-of-process ThinLTO backend, feeds modules plus resolutions into `LTO`, and writes per-task outputs via `AddStream`.
- Risks: correctness depends on complete resolution coverage for every symbol; multi-threaded errors are delayed via `HasErrors` to avoid unsafe early exits; command-line resolution matching has a special promoted-symbol fallback using name suffix stripping; no hidden abstraction around output file naming.
- Study notes: `run()` is the main research target; `CommandLineResolutions` handling explains how linker decisions are injected; `dumpSymtab` is a useful introspection mode for `InputFile` and IR symtab storage format.
