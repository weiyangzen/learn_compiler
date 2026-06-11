# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPreLegalizer.cpp

Source group: `group-006584-47b96e9afa49`
Grouped report: `Docs/researches/groups/group-006584-47b96e9afa49_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVPreLegalizer.cpp`
- Purpose: performs major MIR preparation before legalization: assign SPIR-V types to registers, normalize special intrinsics, manage tracked constants, adjust illegal integer widths, lower helper intrinsics, and clean CFG artifacts.
- Important symbols: `addConstantsToTrack`, `generateAssignInstrs`, `propagateSPIRVType`, `updateRegType`, `processInstr`, `insertBitcasts`, `lowerBitcasts`, `insertInlineAsm`, `insertSpirvDecorations`, `processBlockAddr`, `removeImplicitFallthroughs`, and `SPIRVPreLegalizer::runOnMachineFunction`.
- Dependencies: extensive use of `SPIRVGlobalRegistry`, `SPIRVSubtarget`, `SPIRVUtils`, GlobalISel MIR, LLVM SPIR-V intrinsics, and helper builders like `buildOpName`, `buildOpDecorate`, `addressSpaceToStorageClass`.
- Integration role: this is a central lowering/normalization pass between IR translation and legalizer. It converts backend-specific service intrinsics into typed MIR patterns the rest of the backend expects.
- Risks: a lot of correctness depends on registry consistency and careful erasure order. Nonstandard integer widths are widened unless certain extensions are enabled, with special `G_TRUNC` masking logic to preserve semantics; mistakes here would silently corrupt values.
- Risks: inline asm lowering requires `SPV_INTEL_inline_assembly` and rewrites paired intrinsic/`INLINEASM` instructions together; ordering assumptions are explicit.
- Study notes: `updateRegType` and `processInstr` are shared utilities consumed by post-legalizer. This file also contains many cases where helper intrinsics are erased after metadata or typing side effects are transferred elsewhere.
