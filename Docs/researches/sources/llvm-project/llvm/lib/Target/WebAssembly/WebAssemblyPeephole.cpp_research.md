# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyPeephole.cpp

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyPeephole.cpp`
- Purpose: late machine peephole pass for a few WebAssembly-specific cleanups.
- Important symbols/config: CLI flag `disable-wasm-fallthrough-return-opt`; helpers `maybeRewriteToDrop` and `maybeRewriteToFallthrough`.
- Dependencies/integration: uses `WebAssemblyFunctionInfo` stackification state, `MachineRegisterInfo`, `TargetLibraryInfo`, and libcall-lowering data to recognize memory-intrinsic libcalls.
- Behavior notes: if a memory-intrinsic call result equals the input destination register, it rewrites the def to a fresh dead stackified “drop” reg; it also converts a terminal `RETURN` in the final block into `FALLTHROUGH_RETURN`, inserting copies so operands are stackified.
- Risks/study notes: signature assumptions are strict and fatal on mismatch. The fallthrough-return optimization is last-block sensitive and gated by a flag, suggesting test fragility or debugger sensitivity.
