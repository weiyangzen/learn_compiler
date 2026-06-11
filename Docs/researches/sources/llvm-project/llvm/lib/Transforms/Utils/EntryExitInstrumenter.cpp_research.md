# Research: sources/llvm-project/llvm/lib/Transforms/Utils/EntryExitInstrumenter.cpp

Source group: `group-006688-74210b2df8a4`
Grouped report: `Docs/researches/groups/group-006688-74210b2df8a4_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/EntryExitInstrumenter.cpp`
- Purpose: inserts function-entry and function-exit instrumentation calls based on function attributes, including platform-specific handling for `mcount`-style hooks.
- Important symbols: `insertCall`, `runOnFunction`, `EntryExitInstrumenterPass`, `PostInlineEntryExitInstrumenter`.
- Key configuration: reads attributes `instrument-function-entry`, `instrument-function-exit`, and post-inline variants. Known targets/functions get custom calling conventions/arguments, e.g. `returnaddress` for RISC-V/AArch64/LoongArch and deferred handling for SystemZ.
- Dependencies: IR intrinsics (`returnaddress`), debug info for call locations, target triple queries, legacy/new PM pass plumbing.
- Integration role: shared utility pass for frontend/backend instrumentation schemes such as profiling hooks and `__cyg_profile_func_*`.
- Risks: only a fixed whitelist of instrumentation function names is supported; anything else is fatal. Musttail returns require special placement, naked and `available_externally` functions are skipped, and target-specific ABI assumptions are embedded here.
- Study notes: the implementation “consumes” the function attributes after insertion to avoid duplicate instrumentation if the pass runs again.
