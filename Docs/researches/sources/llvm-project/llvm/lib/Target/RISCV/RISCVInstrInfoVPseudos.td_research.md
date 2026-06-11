# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoVPseudos.td

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoVPseudos.td`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoVPseudos.td/chunk-d8bcb8874da4-00001-of-00002_research.md` |
| 2 | 262144-325257 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoVPseudos.td/chunk-d8bcb8874da4-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d8bcb8874da4-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoVPseudos.td`

This TableGen file defines the infrastructure and many generated pseudo-instruction families for LLVM’s RISC-V Vector (`V`) backend. The visible chunk covers the core type model, operand wrappers, pseudo metadata tables, helper classes, load/store/ALU pseudo multiclasses, intrinsic pattern helpers, and the beginning of concrete pseudo instantiations.

Important symbols and configuration include `AVL`, `vec_policy`, `sew`, `sew_mask`, and `vec_rm`, which model vector length, policy, element width, mask-only SEW, and rounding mode operands. `VLOp`/`GIVLOp`, `VLMax`, and `VLOpFrag` connect SelectionDAG/GlobalISel matching to the pseudo AVL representation. Policy constants `TAIL_AGNOSTIC`, `TU_MU`, `TA_MU`, and `TA_MA` encode tail/mask policy operands used throughout patterns.

The central type system is built around `LMULInfo`, `VTypeInfo`, `GroupVTypeInfo`, and `MTypeInfo`. `MxList` variants enumerate legal LMUL sets for normal, floating, widening, narrowing, and extension cases. The many `VI*`, `VF*`, and `VBF*` records map LLVM scalable vector value types to SEW, LMUL, mask type, scalar type, and register class. Widening/fractional conversion relations are explicitly captured in `AllWidenable*` and `AllFractionable*` defsets.

Pseudo metadata is exported through `GenericTable`s such as `RISCVVPseudosTable`, `RISCVVInversePseudosTable`, `RISCVVIntrinsicsTable`, `RISCVMaskedPseudosTable`, and load/store lookup tables (`RISCVVLETable`, `RISCVVSETable`, `RISCVVLXTable`, segment variants, etc.). These tables are ABI/tooling-relevant because generated C++ code uses them to map pseudos to base instructions, infer `VLMul`/`SEW`, resolve masked/unmasked variants, and select memory pseudo forms.

A large portion of the file is reusable pseudo construction machinery. Classes like `VPseudoUSLoadNoMask`, `VPseudoUSLoadMask`, `VPseudoSLoad*`, `VPseudoILoad*`, `VPseudoUSStore*`, segment load/store classes, unary/binary/ternary variants, rounding-mode variants, tied variants, carry variants, and mask-producing variants define operand layouts and semantic flags. Key flags include `mayLoad`, `mayStore`, `hasSideEffects`, `HasVLOp`, `HasSEWOp`, `HasVecPolicyOp`, `UsesMaskPolicy`, `HasRoundModeOp`, `UsesVXRM`, `hasPostISelHook`, and `IncludeInInversePseudoTable`.

Register overlap handling is a major theme. `GetVRegNoV0` maps vector register classes to versions excluding `v0` for masked operations where destination overlap with the mask register is illegal. Many widening, narrowing, indexed, segment, comparison, and carry pseudos add `@earlyclobber` or `TargetOverlapConstraintType` to encode RISC-V vector overlap legality. Tied pseudos such as `VPseudoTiedBinary*` intentionally model passthrough/source tying to support legal allocation and later conversion.

The multiclasses generate broad instruction families across EEW, SEW, LMUL, mask state, scalar/vector/immediate forms, rounding mode, and scheduling models. Visible examples include unit-stride/strided/indexed loads and stores, mask load/store, segment load/store, mask population/first-set, `vid`, `viota`, compression, integer ALU, shifts, saturated/rounding ALU, widening/narrowing ALU, floating ALU, reductions, conversions, compares, merge/carry operations, and slide/gather forms.

The intrinsic pattern section maps LLVM RISC-V intrinsics to these pseudos. Helpers such as `VPatUnary*`, `VPatBinary*`, `VPatTernary*`, `VPatConversion*`, and reduction/compare multiclasses create SelectionDAG patterns with correct passthrough, mask, VL, SEW/log2SEW, policy, and rounding operands. Predicate selection is handled through `GetVTypePredicates` and `GetVTypeMinimalPredicates`, gating generated patterns on features like integer 64-bit vector support, FP16/BF16/F32/F64 vector support, or minimal FP extension support.

The concrete instantiation block begins under `let Predicates = [HasVInstructions]`. It defines codegen-only pseudos for reading `VLENB`/`VL`, vector spill/reload pseudos, `vsetvli`/`vsetivli` pseudos with special `x0` handling, then instantiates load/store, segment, and integer arithmetic pseudo families. The chunk ends mid-pattern while adding special matching for `vrsub` and `vsub` immediate lowering.

Dependencies visible in this chunk include TableGen base classes and records from surrounding RISC-V backend files: `Pseudo`, `Instruction`, `VReg`/register classes (`VR`, `VRM2`, `VRNoV0`, `GPR`, `FPR*`, etc.), value types (`vint*`, `vfloat*`, `vbool*`, `bf16`), scheduler multiclasses (`VLESched`, `SchedBinary`, etc.), predicates (`HasVInstructions*`), intrinsic names (`int_riscv_*`), operand classes (`GPRMemZeroOffset`, `VMV0`, immediates), and CSR/instruction records (`CSRRS`, `VSETVLI`, `VSETIVLI`).

Risks are concentrated around generated-name conventions and register constraints. `PseudoToVInst` depends on suffix substitutions matching actual instruction names. Mask operand indices in `RISCVMaskedPseudo<MaskIdx=...>` must match operand layouts exactly. Any change to passthrough/policy operands can affect codegen semantics, inactive-lane behavior, and pseudo table consumers. Overlap constraints are subtle and architecture-specific; wrong `@earlyclobber`, `NoV0`, or `TargetOverlapConstraintType` choices could produce illegal vector register allocation. The comments also note legacy policy representation and ongoing migration away from confusing unsuffixed “TA” behavior.

Study notes: read this as the generator layer between RISC-V vector ISA records and LLVM codegen. The most useful mental model is: vector type records define legal SEW/LMUL/register-class combinations; pseudo classes define operand contracts and side-effect flags; multiclasses expand those contracts across legal combinations; pattern classes bind intrinsics to the expanded pseudos; generic tables expose lookup metadata to generated C++. Since this is a partial chunk, concrete instruction definitions after the visible `vsub` pattern are not covered here.

### Chunk 2: `chunk-d8bcb8874da4-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoVPseudos.td`

This chunk defines a large TableGen slice of RISC-V Vector pseudo-instructions and SelectionDAG patterns for integer, fixed-point, floating-point, reduction, mask, and permutation operations. It is organized according to RISC-V Vector spec sections 11-16, first declaring `Pseudo*` instruction multiclasses, then mapping LLVM/RISC-V intrinsics such as `int_riscv_vadd`, `int_riscv_vfadd`, `int_riscv_vredsum`, and `int_riscv_vcompress` onto those pseudos.

Important symbols and configuration include many `defm Pseudo...` declarations backed by multiclasses such as `VPseudoVALU_VV_VX_VI`, `VPseudoVWALU_VV_VX`, `VPseudoVCMPM_VV_VX_VI`, `VPseudoVMAC_VV_VF_AAXA_RM`, and `VPseudoVRED_VS`. Feature gating is controlled by predicates including `HasVInstructions`, `HasVInstructionsAnyF`, `HasVInstructionsI64`, and `HasVInstructionsFullMultiply`. Floating-point pseudos are generally marked `mayRaiseFPException = true`, saturation operations define `VXSAT`, widening reductions set `IsRVVWideningReduction = 1`, and some moves/index pseudos are `isReMaterializable = 1`.

The pattern section is the backend integration point: `VPat*` multiclasses lower intrinsic DAG nodes to generated pseudo-instructions across vector type lists like `AllIntegerVectors`, `AllFloatVectors`, `AllWidenableIntVectors`, `AllWidenableFloatVectors`, `AllVectors`, and filtered subsets such as `IntegerVectorsExceptI64` and `I64IntegerVectors`. Several patterns encode legality or optimization details: shift-left-by-one becomes vector add, `vmsgt` vector-vector lowers via swapped `vmslt`, some compare-immediate forms compensate for missing ISA encodings, and 64-bit high multiply / `vsmul` are gated behind full multiply support.

Dependencies are mostly TableGen definitions from surrounding RISC-V target files: vector type records (`vti`, `fvti`), register classes, intrinsic names, operand fragments like `VLOpFrag`, immediate predicates such as `uimm5`, `simm5_plus1`, and pseudo multiclasses declared earlier in this file or included `.td` files. The code also references concrete base instructions such as `VMV_X_S`, `VMV_S_X`, `VFMV_F_S`, and `VFMV_S_F`, which tie pseudos to real vector scalar move encodings and scheduling resources.

Risks are concentrated in combinatorial coverage and feature predicates. A wrong vector type list, missing `isSEWAware`, incorrect `Log2SEW`, or too-broad predicate can silently select an illegal instruction for a vector profile. The immediate compare rewrites and swapped compare patterns are correctness-sensitive because they encode ISA asymmetries. Floating-point patterns must preserve exception behavior and rounding-mode operands. Masked patterns must preserve passthrough, policy, and `VMV0` mask semantics.

Study notes: read this chunk as generated-instruction plumbing rather than executable logic. The key mental model is: `defm PseudoX` creates pseudo-instruction families for all relevant LMUL/SEW/masking variants, while later `defm : VPat...` connects LLVM intrinsic DAG forms to those pseudos. When modifying or auditing one operation, check both halves: the pseudo declaration and its intrinsic pattern, plus any special filtered vector subsets or feature predicates around it.
