# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_perf.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_perf.s`
Purpose: integration test for Linux perf JIT dump support. The object contains three text sections with line info, CFI, and hand-authored DWARF sections; running with `JITDUMPDIR` and `-perf-support` must emit a perf dump file. Integration role: checks side-effect file generation and availability of unwind/debug metadata for perf. Risk: mostly filesystem/integration, not relocation math.
