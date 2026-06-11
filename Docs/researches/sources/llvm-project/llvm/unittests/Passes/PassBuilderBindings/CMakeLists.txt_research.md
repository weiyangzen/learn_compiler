# Research: sources/llvm-project/llvm/unittests/Passes/PassBuilderBindings/CMakeLists.txt

Source group: `group-007253-853c72b2e067`
Grouped report: `Docs/researches/groups/group-007253-853c72b2e067_research.md`

## `sources/llvm-project/llvm/unittests/Passes/PassBuilderBindings/CMakeLists.txt`
Purpose: defines `PassesBindingsTests`.
Important configuration: links `Support`, `Passes`, `Core`, `Target`, `native`, `AllTargetsInfos`; adds `LLVMTestingSupport`.
Dependencies: C API pass-builder tests need target infrastructure present.
Integration role: build manifest for `llvm-c/Transforms/PassBuilder.h` coverage.
Risks: inclusion of `native` and `AllTargetsInfos` implies host-target initialization dependency in tests.
Study notes: confirms these tests exercise real target-machine creation, not a purely mocked C API.
