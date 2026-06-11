# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyMachineFunctionInfo.h

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyMachineFunctionInfo.h`
- Purpose: declares `WebAssemblyFunctionInfo`, the core mutable per-function backend state for params/results/locals, stackification, local numbering, and frame-base bookkeeping.
- Important symbols/config: vectors `Params`, `Results`, `Locals`, `WARegs`; `BitVector VRegStackified`; vregs for varargs/base/frame; `CFGStackified`; accessors/mutators for all of them; helper declarations matching the `.cpp`.
- Dependencies/integration: consumed by many later passes (`RegStackify`, `RegNumbering`, `ReplacePhysRegs`, `MCInstLower`) as the shared source of Wasm-local/register metadata.
- Risks/study notes: several getters assert that fields were initialized (`VarargVreg`, `FrameBaseVreg`, `FrameBaseLocal`), so pass ordering matters. The class mixes semantic ABI data (params/results) with late-lowering artifacts (WA regs, stackified state), which is convenient but tightly couples pipeline stages.
