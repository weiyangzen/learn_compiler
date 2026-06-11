# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_vtune.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_vtune.s`
Purpose: integration test for VTune JIT event support. The single `main` function has CFI and GNU property notes; running with `-vtune-support` should print method load/unload messages. Integration role: debugger/profiler notification path, not relocation logic. Risk: depends on host feature `intel-jitevents`.
