# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelLowering.h

Source group: `group-006548-219124b8b484`
Grouped report: `Docs/researches/groups/group-006548-219124b8b484_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelLowering.h`
- Purpose: declares `PPCTargetLowering`, the PowerPC backend’s main SelectionDAG lowering interface, plus `llvm::PPC` helper predicates used by TableGen pattern matching.
- Important symbols: the `PPC::is*ShuffleMask` family, `getSplatIdxForPPCMnemonics`, `get_VSPLTI_elt`, `MemOpFlags`, and `AddrMode` are the visible matching/config surface for vector shuffles and load/store addressing.
- Lowering policy is encoded directly in overrides: vector legalization prefers widening for byte-multiple element vectors, splits/promotes `i1` vectors, always uses `i32` shift amounts, treats `ctlz/cttz` as cheap/fast, always inserts atomic fences, and keeps zero-extensions for FP16 libcalls.
- ABI/call lowering is a large part of the header: `CallFlags`, `ccAssignFnForCall`, `LowerFormalArguments_*`, `LowerCall_*`, `LowerReturn`, tail-call eligibility checks, byval alignment, consecutive-register argument handling, exception registers, and AIX/SVR4/32/64-specialized paths.
- Integration role: this header is the bridge between IR/DAG nodes and machine patterns. The Altivec `.td` file in this work item directly depends on the shuffle helpers here, and many `.td` pseudos/pattern nodes in `PPCInstr64Bit.td` correspond to lowering hooks declared here (`Lower*`, atomics, TLS, call nodes, address selection).
- Addressing and memory selection are explicit backend concerns: `SelectAddress*`, `SelectOptimalAddrMode`, `SelectForceXFormMode`, `computeMOFlags`, `AddrModesMap`, and `ReuseLoadInfo` show that PPC load/store formation is heavily subtarget-, type-, and encoding-sensitive.
- Risk areas: endianness-sensitive shuffle recognition, subtarget gating (`P9`, `P10`, `SPE`, pre-P9), ABI splits (AIX vs SVR4), custom atomic expansion/inserters, and the very large private `Lower*` / DAG-combine surface where regressions can easily become target- or opcode-specific.
- Study notes: start from `LowerOperation`, `PerformDAGCombine`, and `LowerCall`/`LowerReturn`; then map individual helper predicates into the `.td` patterns to understand how DAG nodes become concrete Altivec/64-bit instructions.
