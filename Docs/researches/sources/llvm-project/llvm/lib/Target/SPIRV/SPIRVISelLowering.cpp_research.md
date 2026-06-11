# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVISelLowering.cpp

Source group: `group-006582-13cb0b060a31`
Grouped report: `Docs/researches/groups/group-006582-13cb0b060a31_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVISelLowering.cpp`
- Purpose: implements `SPIRVTargetLowering` behavior plus a large post-lowering validation/fixup pass to keep generated machine SPIR-V type-correct and spec-valid.
- Important symbols/configuration:
  - Constructor sets atomic limits: max atomic width `64`, min cmpxchg width `8`.
  - Calling-convention overrides special-case problematic vectors like `v3i1`/`v3i8`.
  - `getTgtMemIntrinsic` decodes SPIR-V memory/atomic intrinsic operands into `IntrinsicInfo`.
  - Inline asm handling: `getConstraintType`, `getRegForInlineAsmConstraint`.
  - Validation helpers:
    - `typesLogicallyMatch`: recursive structural matching for arrays/structs, used for `OpCopyLogical`.
    - `validatePtrTypes`, `validateAccessChain`, `validateGroupWaitEventsPtr`, `validateLifetimeStart`, `validatePtrUnwrapStructField`.
    - `validateFunCallMachineDef`, `validateFunCall`, `validateForwardCalls` handle argument type mismatches, including forward function defs.
  - `finalizeLowering`: the main walk over all machine instructions inserting `OpBitcast`, rewriting boolean arithmetic/bitwise ops to logical ops, fixing constants, and validating OpenCL extended instructions.
  - `enforcePtrTypeCompatibility` and `insertLogicalCopyOnResult`: alternative fixup path using `OpCopyLogical` when pointee/result types only logically match.
- Dependencies: `SPIRVGlobalRegistry`, `SPIRVInstrInfo`, register bank/info classes, LLVM `TargetLowering`, `MachineIRBuilder`, `Intrinsic::spv_*`, and SPIR-V/OpenCL enum sets.
- Integration role: this is the late legalization layer between generic GlobalISel lowering and final SPIR-V emission, compensating for LLVM opaque pointers and IR forms that are not directly spec-valid in SPIR-V.
- Risks:
  - `finalizeLowering` is a broad mutation pass with many opcode-specific cases; missing a case can silently emit invalid SPIR-V.
  - Some paths assume exact operand numbering and machine opcode layout.
  - `llvm_unreachable` on unsupported logical-copy insertion means structurally-matching-but-unhandled types still hard fail.
  - Commented TODOs show incomplete opaque-pointer and atomic casting support.
- Study notes: read `finalizeLowering` top-to-bottom as the backend’s “spec repair” pass. The boolean-op rewrites and pointer-bitcast insertion are the most behaviorally significant pieces.
