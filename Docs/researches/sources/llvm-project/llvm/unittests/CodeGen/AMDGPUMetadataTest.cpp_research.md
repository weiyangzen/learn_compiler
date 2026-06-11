# Research: sources/llvm-project/llvm/unittests/CodeGen/AMDGPUMetadataTest.cpp

Source group: `group-007231-bfd69e079a43`
Grouped report: `Docs/researches/groups/group-007231-bfd69e079a43_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/AMDGPUMetadataTest.cpp`
- Purpose: verifies that AMDGPU PAL metadata attached at IR pass time survives through object emission into the generated ELF.
- Important symbols: custom `ModulePass` `AddMetadataPass`, named metadata key `amdgpu.pal.metadata.msgpack`, fixture `AMDGPUSelectionDAGTest`.
- Dependencies: target initialization, target lookup via `TargetRegistry`, `TargetMachine`, legacy pass manager.
- Integration role: regression test across pass pipeline and asm/object emission boundaries, not just IR metadata attachment.
- Risks: target availability is environment-dependent; the test skips when `amdgcn--amdpal` is unavailable.
- Study notes: the encoded metadata string is MessagePack bytes, but the assertion just checks that `"Vulkan"` appears in the emitted ELF payload.
