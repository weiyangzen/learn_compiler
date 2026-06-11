# Research: sources/llvm-project/llvm/test/CodeGen/SPIRV/lit.local.cfg

Source group: `group-006706-8cd5d286ab16`
Grouped report: `Docs/researches/groups/group-006706-8cd5d286ab16_research.md`

## `sources/llvm-project/llvm/test/CodeGen/SPIRV/lit.local.cfg`
Target gate for `"SPIRV"` plus optional tool feature plumbing when `config.spirv_tools_tests` is enabled. Important dependency is `lit.llvm.llvm_config.add_tool_substitutions` for `spirv-dis`, `spirv-val`, `spirv-as`, and `spirv-link`; risk is external-tool availability divergence from target registration.
