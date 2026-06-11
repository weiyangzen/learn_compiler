# Research: sources/llvm-project/llvm/test/DebugInfo/AMDGPU/print-reg-name.s

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/AMDGPU/print-reg-name.s`
Tests assembly printing of CFI directives for AMDGPU DWARF registers. The visible limitation is documented inline: register names in emitted directives are not yet pretty-printed, so checks expect numeric register ids like `2560` even when source used `v0`.
