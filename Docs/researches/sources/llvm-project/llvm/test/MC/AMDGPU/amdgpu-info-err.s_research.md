# Research: sources/llvm-project/llvm/test/MC/AMDGPU/amdgpu-info-err.s

Source group: `group-006754-1bb56b82b8cf`
Grouped report: `Docs/researches/groups/group-006754-1bb56b82b8cf_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/amdgpu-info-err.s`
Purpose: negative parser coverage for the `.amdgpu_info` block syntax.
Important symbols/configuration: missing function symbol, unknown directive, missing operands for `.amdgpu_use/.amdgpu_call/.amdgpu_indirect_call/.amdgpu_typeid`, and bad token inside a block.
Dependencies/integration: tests top-level parser control flow for the new `.amdgpu_info` mini-language.
Risks/study notes: comment explains an important parser behavior: a failing directive implicitly terminates the block because no explicit block-open state persists at top level.
