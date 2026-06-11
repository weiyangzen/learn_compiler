# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyReplacePhysRegs.cpp

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyReplacePhysRegs.cpp`
- Purpose: replaces remaining explicit physical-register uses with fresh virtual registers once LLVM no longer requires true physical identities.
- Important symbols/config: pass `WebAssemblyReplacePhysRegs`; skips pseudo regs `VALUE_STACK` and `ARGUMENTS`; if replacing the frame register, records the new vreg in `WebAssemblyFunctionInfo`.
- Dependencies/integration: must run before `LiveIntervals` become active; it converts SP/FP-style backend artifacts into ordinary vregs so later coloring/stackification can handle them uniformly.
- Risks/study notes: only explicit operands are rewritten. Pass ordering is critical because later analyses assume the vregized frame base is already installed if needed.
