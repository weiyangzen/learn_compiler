# Research: sources/llvm-project/llvm/test/Other/X86/lit.local.cfg

Source group: `group-006988-4803ef3cefc8`
Grouped report: `Docs/researches/groups/group-006988-4803ef3cefc8_research.md`

## `sources/llvm-project/llvm/test/Other/X86/lit.local.cfg`
Purpose: skip the local test directory unless `X86` is in `config.root.targets`. Important symbol is the target whitelist check. Integration role: target-availability gating rather than tool probing.
