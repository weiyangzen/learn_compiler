# Research: sources/llvm-project/llvm/unittests/XRay/CMakeLists.txt

Source group: `group-007271-5f24d0aaefa7`
Grouped report: `Docs/researches/groups/group-007271-5f24d0aaefa7_research.md`

## `sources/llvm-project/llvm/unittests/XRay/CMakeLists.txt`
- Purpose/configuration: defines the `XRayTests` unittest target, linked against LLVM components `Support` and `XRay`, with sources for FDR, graph, and profile tests.
- Integration/risk: adds a dependency on `intrinsics_gen` and links `LLVMTestingSupport`; the file is the build manifest for this test shard, so missing sources or link-component drift will surface here first.
