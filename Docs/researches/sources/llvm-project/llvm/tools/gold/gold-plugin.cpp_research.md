# Research: sources/llvm-project/llvm/tools/gold/gold-plugin.cpp

Source group: `group-007196-360d3529e5fc`
Grouped report: `Docs/researches/groups/group-007196-360d3529e5fc_research.md`

## `sources/llvm-project/llvm/tools/gold/gold-plugin.cpp`
- Purpose: implementation of the LLVM gold linker plugin for LTO/ThinLTO.
- Important symbols: `onload`, `claim_file_hook`, `all_symbols_read_hook`, `cleanup_hook`, `PluginInputFile`, `claimed_file`, `ResolutionInfo`, `options::process_plugin_option`, `createLTO`, `runLTO`, `addModule`.
- Dependencies: gold `plugin-api.h`, LLVM LTO stack, codegen flags, caching/pruning, time profiler, target init, remarks options, threading.
- Integration role: adapts gold’s callback protocol into LLVM LTO symbol claiming, resolution, optimization, backend execution, cache/index emission, and cleanup.
- Risks: heavy use of process-global mutable state; numerous compatibility shims for older gold/binutils APIs; fatal-error style control flow via `message(LDPL_FATAL, ...)`; distributed ThinLTO path handling relies on delimiter-sensitive string options (`old;new`).
- Study notes: there are three main phases: `onload` captures linker callbacks and plugin options; `claim_file_hook` recognizes bitcode and registers symbols; `all_symbols_read_hook` resolves symbol visibility/resolution, runs LTO, and hands native outputs back to gold. ThinLTO index-only, caching, remarks, sample profiles, and time tracing are all configured through `options::*`.
