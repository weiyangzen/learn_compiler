# Research: sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVLegalizerInfo.cpp

Source group: `group-006560-2d8baafa936b`
Grouped report: `Docs/researches/groups/group-006560-2d8baafa936b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVLegalizerInfo.cpp`
- Purpose: declares the legality lattice and custom legalization behavior for RISC-V GlobalISel. This is where generic MIR types/opcodes become either legal, widened, lowered, libcalls, or custom-expanded.
- Important symbols/configuration: `RISCVLegalizerInfo` constructor builds action tables with `getActionDefinitionsBuilder`. Key predicates are `typeIsLegalIntOrFPVec`, `typeIsLegalBoolVec`, and `typeIsLegalPtrVec`, all gated by RVV capability. `sXLen`, `p0`, and many scalable vector `LLT`s encode the core type model.
- Dependencies: `RISCVSubtarget` feature bits drive almost every decision: `Zbb`, `Zba`, `Zfa`, `Zfh`, `V`, `D`, `M`, `A`, `Zmmul`, `ELen`, `XLen`, unaligned memory support, and constant-pool heuristics. Uses `RISCVMatInt`, `RISCVMachineFunctionInfo`, `RISCVVIntrinsicsTable`, `MachineJumpTableInfo`, and `LegalizerHelper`.
- Integration role: this is the policy engine before instruction selection. It custom-legalizes RV32 “W” forms, RVV mask/vector operations, `va_start`, jump tables, vscale, splats, subvector ops, unaligned scalable-vector loads/stores, and constant-pool decisions. It also ensures RVV intrinsics’ scalar operands are widened to `XLEN`.
- Risks: the constructor encodes a very large amount of feature/type cross-product logic, so regressions tend to come from subtle legality gaps rather than isolated functions. Custom vector legalization is especially delicate: mask vectors are bitcast/zext-shuffled through i8 equivalents, and LMUL/M1 assumptions in subvector code can break if type coverage expands.
- Study notes: first read the constructor to understand legal types and fallback strategy, then `legalizeCustom`, then RVV helpers like `legalizeSplatVector`, `legalizeExtractSubvector`, and `legalizeInsertSubvector`. `shouldBeInConstantPool` is also important because it decides whether instruction selection or constant-pool lowering owns large immediates.
