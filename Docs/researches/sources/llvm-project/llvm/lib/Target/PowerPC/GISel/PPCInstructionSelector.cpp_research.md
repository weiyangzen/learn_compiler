# Research: sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCInstructionSelector.cpp

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCInstructionSelector.cpp`
- Purpose: PowerPC GlobalISel instruction selector, combining generated pattern matching with custom C++ selection for copies, loads/stores, conversions, zero-extend, constant materialization, and constant-pool addressing.
- Important symbols: `PPCInstructionSelector`, `selectImpl`, `selectCopy`, `selectLoadStoreOp`, `selectIntToFP`, `selectFPToInt`, `selectZExt`, `selectI64ImmDirect`, `selectI64Imm`, `selectConstantPool`.
- Dependencies: PowerPC subtarget/instr/register-bank info, `PPCGenGlobalISel.inc`, `MachineIRBuilder`, and `PPCFunctionInfo` for TOC-base tracking.
- Integration: generated matcher handles straightforward patterns; the manual switch in `select()` handles operations with ABI/subtarget-sensitive lowering. Constant-pool selection is explicitly tied to PPC64 little-endian TOC-based code models.
- Risks: support is intentionally narrow. Loads/stores only accept pointer type `p0:64`, constant-pool selection rejects 32-bit and big-endian, and 64-bit immediate materialization still lacks prefixed-instruction support.
- Study notes: the immediate materializer is the richest part here. It enumerates pattern families that fit into 1, 2, or 3 instructions and mirrors classic DAG selector logic rather than relying on generic legalization.
