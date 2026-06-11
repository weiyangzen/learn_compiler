# Research: sources/llvm-project/llvm/test/tools/llvm-dwp/WebAssembly/lit.local.cfg

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwp/WebAssembly/lit.local.cfg`
Purpose: lit gate/config for WebAssembly `llvm-dwp` tests. Important bits: requires `"WebAssembly"` target support and narrows suffixes to `[".s"]`. Dependencies/integration: directory-level test discovery and filtering. Risks/study notes: suffix override means only assembly tests here are considered.
