# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/use-llvm-tool-required/lit.cfg

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/use-llvm-tool-required/lit.cfg`
LLVM-aware `ShTest` config that sets `config.llvm_tools_dir` to its own directory, initializes `lit.llvm`, then calls `use_llvm_tool("found", required=True)` and `use_llvm_tool("not-found", required=True)`. Integration role is verifying required-tool lookup emits a fatal error when absent. Dependencies are `lit.util.abs_path_preserve_drive` and `lit.llvm`.
