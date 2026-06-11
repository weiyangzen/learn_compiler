# Research: sources/llvm-project/llvm/tools/llvm-profgen/llvm-profgen.cpp

Source group: `group-007212-cf57f82c7b23`
Grouped report: `Docs/researches/groups/group-007212-cf57f82c7b23_research.md`

## `sources/llvm-project/llvm/tools/llvm-profgen/llvm-profgen.cpp`
- Purpose: CLI entrypoint for the sample-PGO profile generation tool.
- Important configuration: defines major input flags `--perfscript`, `--perfdata`, `--unsymbolized-profile`, `--llvm-sample-profile`, `--binary`, `--pid`, `--debug-binary`, `--data-access-perftrace`, `--etm`, `--etm-trace-id`, and `--target-triple`.
- Important symbols: `validateCommandLine()` enforces one input source and flag combinations; `getInputFile()` chooses the runtime input format; `main()` wires together target initialization, binary loading, reader selection, generator creation, generation, and writing.
- Dependencies: uses `PerfReader`, `ETMReader`, `ProfiledBinary`, `ProfileGenerator`, LLVM command-line/init/target APIs, and `SampleProfileReader` for imported sample profiles.
- Integration role: orchestration only; all heavy work is delegated to `ProfiledBinary`, readers, and generators.
- Risks: option validation is centralized here, so unsupported combinations can only be understood by reading this file. Data-access perf traces are explicitly rejected for CS or pseudo-probe flows.
- Study notes: the two top-level execution modes are “import/transform existing LLVM sample profile” and “parse raw trace input then generate profile”; `SkipSymbolization` short-circuits after reading/parsing raw inputs.
