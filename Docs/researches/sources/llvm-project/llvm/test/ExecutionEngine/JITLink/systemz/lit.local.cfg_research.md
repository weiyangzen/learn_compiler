# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/lit.local.cfg

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/systemz/lit.local.cfg`
Purpose: gating config. It marks the directory unsupported unless `SystemZ` is in `config.root.targets`. Integration role: prevents irrelevant target runs. Risk is minimal but target-name dependent.
