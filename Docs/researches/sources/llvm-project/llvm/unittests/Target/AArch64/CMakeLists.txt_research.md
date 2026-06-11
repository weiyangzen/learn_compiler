# Research: sources/llvm-project/llvm/unittests/Target/AArch64/CMakeLists.txt

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/AArch64/CMakeLists.txt`
- Purpose: declares the AArch64 target-unit-test target and its link-time component requirements.
- Important symbols/config: include paths point at source and generated AArch64 backend directories; `LLVM_LINK_COMPONENTS` includes codegen, MC, MIR parser, SelectionDAG, GlobalISel, and target parser pieces.
- Dependencies/integration: `add_llvm_target_unittest(AArch64Tests ...)` aggregates multiple AArch64-specific test sources into one unittest binary.
- Risks/study notes: link-component list shows the test binary depends on both generic codegen infrastructure and AArch64 backend implementation details.
