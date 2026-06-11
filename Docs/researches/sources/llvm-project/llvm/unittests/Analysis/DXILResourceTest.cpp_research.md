# Research: sources/llvm-project/llvm/unittests/Analysis/DXILResourceTest.cpp

Source group: `group-007226-df25b03a6d9c`
Grouped report: `Docs/researches/groups/group-007226-df25b03a6d9c_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/DXILResourceTest.cpp`
Purpose: validates DXIL resource type interpretation, annotation bitfields, and metadata emission for many HLSL resource kinds.

- Important symbols: local `MDBuilder`, assertion helpers `EXPECT_MDEQ` and `EXPECT_PROPS_EQ`, core types `dxil::ResourceTypeInfo` and `dxil::ResourceInfo`.
- Dependencies: `DXILResource.h`, `TargetExtType`, `DataLayout`, `GlobalVariable`, metadata APIs (`MDTuple`, `MDString`, `ConstantAsMetadata`).
- Integration role: covers SRV/UAV/raw buffer/structured buffer/typed texture/multisample texture/feedback texture/cbuffer/sampler cases, including flags like `GloballyCoherent`, ROV, counter direction, resource kind, element type/count, stride/alignment, and emitted metadata tuple structure.
- Risks: tests rely on hard-coded annotation integers and metadata tuple layouts; these are effectively ABI checks for DXIL lowering metadata, so intentional format changes will require broad updates.
- Study notes: the file is a compact catalog of how LLVM models DXIL resources through target extension types and how those map to annotation payloads.
