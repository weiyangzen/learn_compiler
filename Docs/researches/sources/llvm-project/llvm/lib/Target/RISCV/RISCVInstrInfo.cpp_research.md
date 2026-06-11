# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfo.cpp

Source group: `group-006566-c0bc0cdff9ea`
Grouped report: `Docs/researches/groups/group-006566-c0bc0cdff9ea_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfo.cpp`

- Purpose: main `TargetInstrInfo` implementation for the RISC-V backend at MachineInstr level. It covers register copies, stack-slot loads/stores, branch analysis/insertion, machine-combiner transforms, outlining, instruction verification, MIR comments, vector-specific helpers, and late codegen legality/simplification decisions.
- Important configuration and generated data:
  - Pulls in generated instruction/compression/searchable-table code via `RISCVGenInstrInfo.inc`, `RISCVGenCompressInstEmitter.inc`, and `RISCVGenSearchableTables.inc`.
  - Defines backend tuning flags: `riscv-prefer-whole-register-move`, `riscv-force-machine-combiner-strategy`, and `riscv-outliner-regsave`.
  - Tracks RVV spill/reload statistics with `NumVRegSpilled` and `NumVRegReloaded`.
- Core instruction semantics:
  - `getNop()` chooses `C_NOP` when `Zca` is present, otherwise emits `ADDI x0, x0, 0`.
  - `isLoadFromStackSlot` / `isStoreToStackSlot` recognize scalar and RVV whole-register frame accesses, including scalable `TypeSize` for RVV.
  - `copyPhysReg` handles many class-specific copies: GPR, GPR pair, CSR->GPR, FP classes, GPR<->FP moves, and RVV via `copyPhysRegVector`.
  - `movImm` delegates constant synthesis to `RISCVMatInt::generateInstSeq`; `mulImm` emits shift/add, `SHXADD`, `MUL`, or multi-step fallback sequences depending on the constant and subtarget.
- RVV-heavy integration role:
  - `copyPhysRegVector` is a key lowering path for physical vector copies; it reasons about LMUL/NF, tuple overlap, reverse copy order, and opportunistically converts whole-register moves into `vmv.v.v` / `vmv.v.i` when surrounding `vsetvli` state and defining instruction semantics make that safe.
  - RVV spill/reload/store/load helpers select between whole-register ops (`VLxRE8_V` / `VSxR_V`) and Zvlsseg-related pseudos, and mark frame objects with `TargetStackID::ScalableVector`.
  - Vector reassociation/commutation logic is extensive and depends on matching SEW/VL/policy/mask/FRM/VXRM state, not just opcode shape.
- CFG and predication behavior:
  - Branch helpers (`analyzeBranch`, `insertBranch`, `removeBranch`, `reverseBranchCondition`, `optimizeCondBranch`, `isBranchOffsetInRange`) model RISC-V branch forms plus vendor/extension opcodes such as `QC_*`, `CV_*`, `NDS_*`.
  - `foldMemoryOperandImpl` and `optimizeSelect` support short-forward-branch predicated pseudos (`PseudoCC*`) when subtarget features allow them.
  - `insertIndirectBranch` shows long-branch expansion mechanics, scavenging or spilling a scratch GPR and coordinating with `RISCVMachineFunctionInfo`.
- MachineCombiner and late optimization:
  - Supports fused FP multiply-add formation, `SHXADD` reassociation patterns, RVV reassociation, and associative/commutative reasoning with inverse-opcode support.
  - `finalizeInsInstrs` propagates FRM operands/implicit `FRM` uses to newly synthesized FP instructions.
  - `simplifyInstruction` aggressively canonicalizes many arithmetic/branch idioms into `ADDI`/`ADDIW` or simpler branches.
- Verification and ABI/tooling relevance:
  - `verifyInstruction` is a large backend-specific validator for immediate classes, AVL/SEW/VL/policy consistency, vector rounding operands, and dynamic FRM usage.
  - `getInstSizeInBytes` handles compressed encodings, NTL hints, inline asm, stackmaps/patchpoints/statepoints, and patchable-function/XRay sizing, so it directly affects relaxation, bundling, outlining, and instrumentation accounting.
  - Serialization hooks expose RISC-V direct target flags and machine-mem operand target flags for MIR stability.
- Outliner and codegen pipeline integration:
  - Outlining logic checks linkability/section safety, tail-call feasibility, X5 availability, CFI completeness, and optional save/restore of `X5` via temporary registers.
  - Pipelining analysis packages loop-branch condition state into `RISCVPipelinerLoopInfo`.
  - Helpers like `isHighLatencyDef`, `isVRegCopy`, `requiresNTLHint`, `isSafeToMove`, load/store pairing, and trivial disjointness feed generic passes with RISC-V-specific answers.
- Risks and study notes:
  - Many transforms are feature-gated and operand-layout-sensitive; small mistakes in opcode tables, operand indices, or policy bits can silently miscompile.
  - RVV logic is the highest-risk area: scalable sizes, tuple overlap, widening/reduction exceptions, mask/policy equality, and pseudo/base-opcode translation all interact.
  - A good study path is: stack-slot recognition -> `copyPhysReg`/`copyPhysRegVector` -> branch/predication helpers -> combiner/reassociation -> verifier/outliner, because those show the major backend responsibilities and their dependencies on `RISCVII`, `RISCVVType`, `MachineRegisterInfo`, and generated opcode metadata.
