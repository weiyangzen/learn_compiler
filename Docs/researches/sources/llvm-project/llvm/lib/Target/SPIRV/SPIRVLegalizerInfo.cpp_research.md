# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizerInfo.cpp

Source group: `group-006583-bd22d8068d02`
Grouped report: `Docs/researches/groups/group-006583-bd22d8068d02_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizerInfo.cpp`
- Purpose: defines GlobalISel legalization rules and custom legalization helpers for the SPIR-V backend.
- Important symbols/configuration: constructor `SPIRVLegalizerInfo::SPIRVLegalizerInfo` builds a large legality table over scalar/vector/pointer LLTs; `MaxVectorSize` is shader-sensitive (`4` for shaders, `16` otherwise); helper predicates support extended integer modes gated by extensions; custom handlers include `legalizeLoad`, `legalizeStore`, `legalizeSpvBitcast`, `legalizeSpvInsertElt`, `legalizeSpvExtractElt`, `legalizeSpvConstComposite`, `legalizeIsFPClass`, and pointer-comparison fallback in `legalizeCustom`.
- Dependencies/integration: coupled to `SPIRVSubtarget`, `SPIRVGlobalRegistry`, GlobalISel `LegalizerHelper`, `MachineIRBuilder`, and SPIR-V-specific intrinsics/opcodes; converts between generic ops and SPIR-V intrinsics (`spv_bitcast`, `spv_extractelt`, `spv_insertelt`, `spv_gep`) to preserve SPIR-V typing semantics.
- Behavior notes: oversized/non-power-of-two vectors are often scalarized, split, or rebuilt with temporary stack storage; `G_BITCAST` is intentionally round-tripped through `spv_bitcast`; `G_IS_FPCLASS` is lowered manually while assigning SPIR-V types to every intermediate.
- Risks/study notes: this file centralizes many environment-dependent legality decisions, so regressions here can be wide; helper paths assume correct SPIR-V type assignments in `GR`; load/store vector splitting depends on memory operand alignment/offset propagation; the `G_IS_FPCLASS` lowering is intricate and worth separate study for type-assignment discipline.
