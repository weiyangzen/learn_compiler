# Research: sources/llvm-project/llvm/unittests/MIR/CMakeLists.txt

Source group: `group-007252-a0565779aa0d`
Grouped report: `Docs/researches/groups/group-007252-a0565779aa0d_research.md`

## `sources/llvm-project/llvm/unittests/MIR/CMakeLists.txt`
- Purpose: defines the `MIRTests` unittest target.
- Important configuration: `LLVM_LINK_COMPONENTS` includes `${LLVM_TARGETS_TO_BUILD}`, `Analysis`, `CodeGen`, `CodeGenTypes`, `Core`, `FileCheck`, `MC`, `MIRParser`, `Passes`, `Support`, `Target`, `TargetParser`; sources are `MachineMetadata.cpp` and `MachineStableHashTest.cpp`.
- Dependencies: links `LLVMTestingSupport` privately in addition to the named LLVM components.
- Integration role: builds the MIR-focused unit test binary and ensures target backends and MIR infrastructure are present for parser/printer/hash coverage.
- Risks: broad target linkage increases build surface; tests can silently skip at runtime when a backend is unavailable even though the binary builds.
- Study notes: this target is intentionally narrow: parser/printer/metadata/hash behavior, not generic machine IR transforms.
