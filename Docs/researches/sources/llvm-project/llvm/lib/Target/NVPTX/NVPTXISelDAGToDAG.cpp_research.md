# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXISelDAGToDAG.cpp

Source group: `group-006541-1753b6bdf8ba`
Grouped report: `Docs/researches/groups/group-006541-1753b6bdf8ba_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXISelDAGToDAG.cpp`
- Purpose: core DAG-to-DAG instruction selector for NVPTX, handling custom memory ops, atomics/fences, address-space casts, vector packing/unpacking, PTX-specific intrinsics, jump tables, and several backend-specific combines.
- Important symbols/configuration: `Select`, `tryLoad/tryStore/tryLoadVector/tryStoreVector/tryLDU/tryLDG`, `tryIntrinsicChain`, `tryIntrinsicVoid`, `SelectAddrSpaceCast`, `tryBFE`, `tryBF16ArithToFMA`, `insertMemoryInstructionFence`, `getOperationOrderings`, `getFenceOp`, `selectAtomicSwap128`, `selectBR_JT`, `NVPTXScopes`. Hidden flags: `-nvptx-rsqrt-approx-opt`, `-nvptx-mad-wide-opt`.
- Dependencies: `NVPTXISelDAGToDAG.h`, `NVPTXSubtarget`, `NVPTXTargetLowering`, NVVM/NVPTX intrinsics, LLVM SelectionDAG, syncscope/atomic ordering support, jump table info.
- Integration role: turns legalized generic DAG nodes and NVPTXISD nodes into concrete NVPTX machine nodes, while also enforcing PTX ISA feature/version rules and memory-model lowering strategy.
- Risks: many fatal-error conditions document unsupported memory-ordering/scope combinations, unsupported address-space casts, unsupported cluster/shared32 modes, and unsupported tcgen instructions on subtargets. Some logic is intentionally temporary or workaround-based (`EnableMADWide` comment).
- Study notes: memory-order lowering is a major part of this file and encodes PTX-specific semantics for volatile, relaxed, seq_cst, MMIO, and scope resolution; address selection normalizes `[base + 32-bit signed offset]`; invariant global loads can become `ld.global.nc` (`LDG` path).
