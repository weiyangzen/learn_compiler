# Research: sources/llvm-project/llvm/unittests/Target/CMakeLists.txt

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/CMakeLists.txt`
- Purpose: top-level dispatcher for per-target unittest subdirectories plus a target-machine options unittest.
- Important symbols/config: iterates `LLVM_TARGETS_TO_BUILD` and conditionally `add_subdirectory(${t})`; separately defines `TargetMachineCTests` linked against `Core`, `Target`, and all target codegen/desc/info aggregates.
- Dependencies/integration: this file is the fan-out point connecting enabled backend names to target-specific unittest trees.
- Risks/study notes: only directories matching enabled targets are included, so test availability is build-configuration dependent.
