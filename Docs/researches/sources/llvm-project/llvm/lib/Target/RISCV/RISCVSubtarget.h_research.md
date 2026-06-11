# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSubtarget.h

Source group: `group-006576-f8f565473046`
Grouped report: `Docs/researches/groups/group-006576-f8f565473046_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSubtarget.h`
Purpose: declaration of the RISC-V subtarget object, including generated feature accessors, tune-data access, vector-length helpers, ABI queries, and codegen policy hooks.

Important symbols/configuration: `RISCVTuneInfo` bundles per-CPU tuning knobs such as alignment, prefetching, memset/memcpy thresholds, jump-table cutoff, PostRA scheduling direction, and jump cost. The class stores generated feature bits, vector-length bounds (`ZvlLen`, `RVVVectorBitsMin/Max`), reserved registers, and owned helper objects (`FrameLowering`, `InstrInfo`, `TLInfo`, SelectionDAG/GlobalISel state). Convenience predicates aggregate extension semantics, e.g. `hasCLZLike`, `hasCZEROLike`, `hasVInstructionsAnyF`, `hasOptimizedSegmentLoadStore`.

Dependencies: includes most core RISC-V backend headers plus generated subtarget and macro-fusion declarations. `ParseSubtargetFeatures` and many feature members come from TableGen output.

Integration role: canonical target capability surface used by instruction selection, lowering, schedulers, and target passes. `RISCVTargetMachine` constructs one per `(CPU, tune, FS, RVV bounds)` combination.

Risks: some semantics are non-obvious, especially vector helpers where `hasVInstructions()` is implemented as `HasStdExtZve32x` rather than a direct “V” bit. `expandVScale` assumes exact VLEN knowledge only when min==max. Constructor parameter names in declaration/comments are easy to confuse with the actual implementation’s `RVVVectorBitsMax`.

Study notes: the dense convenience API is worth reading alongside `RISCVSubtarget.cpp`; many backend legality and optimization decisions are expressed through these helpers rather than raw feature bits.
