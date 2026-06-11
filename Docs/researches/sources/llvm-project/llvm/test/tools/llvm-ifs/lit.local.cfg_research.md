# Research: sources/llvm-project/llvm/test/tools/llvm-ifs/lit.local.cfg

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ifs/lit.local.cfg`
Purpose: local lit configuration declaring recognized test suffixes for `llvm-ifs` tests. Important configuration is `config.suffixes = [".ll", ".s", ".test", ".yaml", ".ifs"]`. Integration role: expands test discovery to LLVM IR, assembly, YAML, and interface-description files in this subtree. Risk/study note: broad suffix lists can accidentally pick up helper files if directory layout changes.
