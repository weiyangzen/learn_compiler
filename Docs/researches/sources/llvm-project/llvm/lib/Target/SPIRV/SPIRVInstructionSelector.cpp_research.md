# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInstructionSelector.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInstructionSelector.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInstructionSelector.cpp/chunk-a5045a119cc1-00001-of-00002_research.md` |
| 2 | 262144-289658 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInstructionSelector.cpp/chunk-a5045a119cc1-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a5045a119cc1-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInstructionSelector.cpp`

This chunk implements most of the SPIR-V GlobalISel instruction selector: it converts generic machine IR opcodes and SPIR-V LLVM intrinsics into SPIR-V MachineInstr opcodes, assigns SPIR-V ID-like register types, folds/removes dead instructions, and emits target-specific lowering sequences where TableGen patterns are insufficient.

Important symbols and structures:
- `SPIRVInstructionSelector`: target `InstructionSelector` subclass holding `STI`, `TII`, `TRI`, `RBI`, `SPIRVGlobalRegistry &GR`, and current `MachineRegisterInfo *MRI`.
- `spvSelect(...)`: central dispatcher from generic opcodes such as `G_LOAD`, `G_STORE`, `G_ICMP`, `G_FCMP`, `G_BITREVERSE`, `G_BUILD_VECTOR`, atomics, fences, branches, and intrinsics into SPIR-V-specific selection helpers.
- `selectIntrinsic(...)`: large intrinsic dispatcher for `llvm.spv.*` intrinsics, HLSL/Vulkan resource operations, subgroup/wave ops, image sampling/query/write, barriers, dot products, derivatives, masked gather/scatter, and metadata/control-flow pseudos.
- Helper structs `ImageOperands` and `SplitParts` model optional image operands and 64-bit lane splitting.
- Utility helpers build constants, zero/one values, memory operands, SPIR-V type IDs, resource pointers, copies, spec constant wrappers, and NonUniform decorations.

Dependencies are tightly coupled to LLVM CodeGen and the SPIR-V backend:
- GlobalISel infrastructure: `InstructionSelector`, `MachineIRBuilder`, `MachineRegisterInfo`, `MachineInstrBuilder`, generated `SPIRVGenGlobalISel.inc`.
- SPIR-V backend registries and descriptors: `SPIRVGlobalRegistry`, `SPIRVInstrInfo`, `SPIRVRegisterInfo`, `SPIRVSubtarget`, `SPIRVBaseInfo`.
- LLVM IR metadata/types/constants: `Intrinsic::ID`, `APFloat`, `APInt`, `TargetExtType`, `DiagnosticInfoUnsupported`.
- Subtarget capability checks drive legality: SPIR-V version, shader vs non-shader mode, Vulkan OS, extended instruction sets, and extensions such as `SPV_KHR_fma`, `SPV_KHR_integer_dot_product`, `SPV_INTEL_masked_gather_scatter`, `SPV_INTEL_variable_length_array`, `SPV_EXT_demote_to_helper_invocation`.

Integration role:
- `setupMF` installs the current function into `GR`.
- `resetVRegsType` normalizes virtual register LLTs to SPIR-V ID-sized types and syncs `ASSIGN_TYPE` register classes before selection.
- `select` performs dead-instruction pruning, handles already-selected SPIR-V instructions, folds/removes `ASSIGN_TYPE`, delegates simple cases to generated `selectImpl`, and otherwise calls `spvSelect`.
- Many emitted instructions immediately call `constrainAllUses(TII, TRI, RBI)`, making register class consistency central to correctness.
- The global registry is not just a cache; it is used for type lookup, constant/global reuse, name/decorate emission, resource binding globals, and invalidation when instructions are erased.

Notable lowering behavior:
- Generic math often maps to `OpExtInst` in `OpenCL.std` or `GLSL.std.450`, with fallback ordering determined by `STI.canUseExtInstSet`.
- Atomics derive scope and memory semantics from LLVM memory operands and storage class.
- Loads/stores special-case resource image pointers and typed buffers, producing `OpImageRead`, `OpImageFetch`, or `OpImageWrite`.
- Image sampling builds `OpSampledImage` and selects implicit/explicit LOD and Dref opcodes based on `ImageOperands`.
- Vector construction chooses `OpConstantComposite` if all operands are constants, otherwise `OpCompositeConstruct`.
- Several 8/16/64-bit operations are expanded to legal 32-bit SPIR-V forms for Vulkan/shader restrictions, especially popcount, bitreverse, and first-bit operations.
- Boolean integer conversions use `OpSelect`; integer-to-bool truncation uses bitwise-and-one plus compare-not-zero.
- Resource non-uniform indexing emits `NonUniformEXT` and recursively decorates result users.

Risks and sharp edges:
- Several side-effect and dead-code decisions are hand-maintained lists (`intrinsicHasSideEffects`, `isOpcodeWithNoSideEffects`); comments explicitly warn they can be missed when adding intrinsics.
- Many paths use `assert`, `report_fatal_error`, or assume operand layouts for intrinsics; malformed or newly changed intrinsic signatures can fail hard.
- Some image handle loading comments acknowledge known invalid-code risks when loads are in different basic blocks.
- Capability checks are uneven: some unsupported cases diagnose, some return `false`, and some silently fall back to copies or no-ops.
- SPIR-V validity depends on subtle type and storage-class matching, especially pointer casts, access chains, image result widening, and spec constants.
- The chunk ends mid-function in `selectFirstBitHigh`, so first-bit lowering is only partially visible.

Study notes:
- Start with `select` and `spvSelect` to understand the control flow from generic MachineInstr to SPIR-V opcode.
- Then study `selectIntrinsic`; it is the main map between LLVM SPIR-V intrinsics and backend emission.
- Track how every helper uses `GR.getSPIRVTypeForVReg`, `GR.getSPIRVTypeID`, and `createVirtualRegister`; type registry state is the backbone of this file.
- Pay special attention to capability-dependent branches because the same IR can lower differently for Vulkan, OpenCL-style logical SPIR-V, physical SPIR-V, shader mode, and extension availability.

### Chunk 2: `chunk-a5045a119cc1-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVInstructionSelector.cpp` Chunk Notes

**Purpose:**  
This chunk implements SPIR-V GlobalISel instruction selection helpers for several LLVM generic operations and SPIR-V intrinsics. It lowers first-bit queries, allocas/frame indices, abort/trap operations, branches, phis, global values, math intrinsics, builtin input loads, and resource handle loading into SPIR-V `MachineInstr`s.

**Important symbols/configuration:**
- `selectFirstBitLow`, visible tail of first-bit-high logic: handles 16/32/64-bit integer widths and emits `GL::FindILsb`/related extended instructions, with unsupported diagnostics for other widths.
- `selectAllocaArray`: emits `OpVariableLengthArrayINTEL`; adds `Alignment` decoration outside shader mode.
- `isConcreteSPIRVType`: local validator for `SPV_KHR_abort` message types. Accepts numeric scalars, physical pointers, vectors, matrices, arrays, structs recursively; rejects bool/void/opaque/abstract types.
- `selectAbort`: lowers `llvm.spv.abort` to `OpAbortKHR` after concrete-type validation.
- `selectTrap`: lowers `G_TRAP`/`G_UBSANTRAP` to `OpAbortKHR` only when `SPV_KHR_abort` is enabled; otherwise silently drops them.
- `selectFrameIndex`: emits function-scope `OpVariable` at the required function-entry variable position.
- `selectBranch` / `selectBranchCond`: compensate for backward selector traversal and SPIR-V’s explicit branch requirements.
- `selectPhi`: converts generic phi shape into `TargetOpcode::PHI`.
- `selectGlobalValue`: handles unnamed globals, functions-as-values, function pointer extension behavior, global variable declarations/definitions, linkage import handling, storage class selection, and AMD externally-initialized decoration via `HostAccessINTEL`.
- `selectLog10`: uses OpenCL `log10` when available; otherwise lowers through GLSL `Log2 * 0.30103`, carefully matching FP precision.
- `selectFpowi`: maps to OpenCL `pown` or GLSL `Pow(base, OpConvertSToF(exp))`.
- `selectModf`: builds OpenCL `modf` scaffolding using a function-scope `OpVariable`, returns fractional part, and loads integral part.
- `loadVec3BuiltinInputID` / `loadBuiltinInputID`: create decorated Input globals for builtins and emit loads/extracts.
- `widenTypeToVec4`: normalizes scalar/vector type to a 4-lane vector type.
- `loadHandleBeforePosition`: handles `spv_resource_handlefrombinding`, creates resource pointer, and loads/copies image or structured-buffer handles.
- `errorIfInstrOutsideShader`: central shader-only guard.
- `createSPIRVInstructionSelector`: factory returning `SPIRVInstructionSelector`.

**Dependencies and integration role:**  
This code depends heavily on target helpers and registries visible through `GR`, `STI`, `TII`, `TRI`, `RBI`, `MRI`, and `MachineIRBuilder`. It integrates LLVM GlobalISel generic opcodes and intrinsics with SPIR-V-specific opcodes, storage classes, decorations, capabilities, extended instruction sets, and target extension availability.

Important external concepts used in this chunk include:
- SPIR-V opcodes: `OpVariable`, `OpLoad`, `OpBranch`, `OpBranchConditional`, `OpAbortKHR`, `OpExtInst`, `OpConstantNull`, `OpUndef`, `OpCompositeExtract`, `OpVariableLengthArrayINTEL`.
- SPIR-V decorations/capabilities/extensions: `Alignment`, `HostAccessINTEL`, `SPV_KHR_abort`, `SPV_INTEL_function_pointers`, `RuntimeDescriptorArrayEXT`.
- Extended instruction sets: `OpenCL_std`, `GLSL_std_450`.
- LLVM machine IR concepts: `MachineInstr`, `MachineBasicBlock`, virtual registers, `G_BR`, `G_BRCOND`, `G_TRAP`, `G_UBSANTRAP`, PHIs, frame indices, globals.

**Risks and sharp edges:**
- `selectBranchCond` assumes `MBB.getNextNode()` exists when relying on fallthrough; malformed terminal blocks could be risky.
- `selectTrap` silently drops traps when `SPV_KHR_abort` is unavailable, which is intentional here but semantically lossy.
- `isConcreteSPIRVType` recursively follows aggregate element types without an explicit visited set; recursive/invalid type graphs would be problematic if possible upstream.
- `selectGlobalValue` has nuanced behavior for function operands depending on `SPV_INTEL_function_pointers`; without the extension, functions become null constants.
- `selectLog10` precision handling is important: the constant must match scalar FP semantics or SPIR-V validation can fail for narrow types.
- `selectModf` only implements the OpenCL path; the GLSL path asserts false because `GL::Modf` is deprecated.
- Builtin input helpers synthesize globals and assume operand forms, e.g. constant immediate index wrapped in a type assignment.
- Resource handle loading behavior differs for structured buffers versus images; wrong type classification would produce wrong `OpCopyObject`/`OpLoad`.

**Study notes:**  
This chunk is useful for understanding how the SPIR-V backend bridges LLVM generic operations into SPIR-V’s stricter structural model. Pay attention to places where instruction selection must also satisfy SPIR-V layout rules, such as function-scope `OpVariable` placement, explicit branch targets, type-ID operands, storage classes, and decorations. The code repeatedly uses `GR` as the central authority for SPIR-V type creation, lookup, register typing, global construction, and constants.
