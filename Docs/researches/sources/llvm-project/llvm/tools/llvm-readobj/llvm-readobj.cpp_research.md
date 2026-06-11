# Research: sources/llvm-project/llvm/tools/llvm-readobj/llvm-readobj.cpp

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-readobj/llvm-readobj.cpp`
- Purpose: top-level `llvm-readobj` driver; parses options, creates the right dumper, and dispatches printing by object format and requested view.
- Key symbols/config: generated option table from `Opts.inc`, global `opts::*` state, `createDumper`, `dumpObject`, `dumpArchive`, `dumpMachOUniversalBinary`, `dumpInput`, and `createWriter`; symbol sorting is assembled through `SymbolComparator`.
- Integration, risks, study notes: this is the orchestration hub for all object/resource/archive types. Option post-processing (`--all`, `--headers`, JSON output, format-specific branches) is centralized here, and the Mach-O universal error path appears to call `takeError()` twice on the same `Expected`, which is a visible bug candidate.
