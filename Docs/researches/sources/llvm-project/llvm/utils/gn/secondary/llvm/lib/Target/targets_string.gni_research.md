# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/targets_string.gni

Source group: `group-007289-f24d42f5d2b8`
Grouped report: `Docs/researches/groups/group-007289-f24d42f5d2b8_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/lib/Target/targets_string.gni`
Purpose: derives a space-separated string of built targets. Key symbol: `llvm_targets_to_build_string`. Integration: used in lit/test configuration and `llvm-config` variable generation. Risks/study: simple helper, but many configs assume its formatting matches CMake expectations.
