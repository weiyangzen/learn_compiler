# Research: sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizerInfo.h

Source group: `group-006583-bd22d8068d02`
Grouped report: `Docs/researches/groups/group-006583-bd22d8068d02_research.md`

## `sources/llvm-project/llvm/lib/Target/SPIRV/SPIRVLegalizerInfo.h`
- Purpose: declares the SPIR-V `LegalizerInfo` subclass.
- Important symbols: members `const SPIRVSubtarget *ST`, `SPIRVGlobalRegistry *GR`; overrides `legalizeCustom` and `legalizeIntrinsic`; private helpers `legalizeIsFPClass` and `legalizeBitcast`.
- Dependencies/integration: includes `SPIRVGlobalRegistry.h` and GlobalISel `LegalizerInfo.h`; serves as the bridge between generic legalization infrastructure and SPIR-V-specific typing/extension logic.
- Study note: the header shows the custom legalizer surface area is intentionally narrow; most opcode handling is data-driven in the constructor.
