# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVTargetMachine.cpp

Source group: `group-006576-f8f565473046`
Grouped report: `Docs/researches/groups/group-006576-f8f565473046_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVTargetMachine.cpp`
Purpose: top-level target machine implementation and pass-pipeline definition for RISC-V, including target registration, subtarget caching, machine scheduler creation, and custom pass sequencing.

Important symbols/configuration: many hidden `cl::opt` flags gate backend behavior: copy elimination, global merge, machine combiner, RVV min/max bits, copy propagation, dead-def elimination, sink/fold, loop-data prefetch, vector-mask mutation, machine pipeliner, CFI inserter, select optimization. `LLVMInitializeRISCVTarget` registers targets and many RISC-V passes. `getSubtargetImpl` computes per-function CPU/features and RVV bounds, validates/clamps them, and caches `RISCVSubtarget` instances by a composite key. `RISCVPassConfig` defines the RISC-V pass pipeline across IR, SelectionDAG/GlobalISel, SSA, regalloc, pre-emit, and post-RA phases.

Dependencies: ties together the whole backend: `RISCVSubtarget`, `RISCVMachineScheduler`, `RISCVMachineFunctionInfo`, object file lowering, TTI, many target passes, MIR YAML support, macro fusion, and generic scheduler infrastructure.

Integration role: this is the backend orchestrator. It decides which passes run, when pseudo instructions expand, where vector-specific mutations and VSETVLI insertion occur, how RVV-only register allocation is layered onto normal allocation, and how MachineScheduler instances are customized with macro fusion, load/store clustering, and vector-mask mutation.

Risks: pass ordering is delicate. Comments already call out correctness constraints around copy propagation, outliner interaction, branch relaxation, push/pop optimization before pseudo expansion, and late atomic pseudo expansion. The RVV min/max normalization logic mutates both values; subtle changes can affect fixed-length vectorization legality and subtarget cache keys.

Study notes: focus on three areas: subtarget-key construction with function attributes and `vscale_range`, the custom `RISCVPassConfig` pipeline, and the split RVV register allocator flow (`createRVVRegAllocPass` before normal allocation stages).
