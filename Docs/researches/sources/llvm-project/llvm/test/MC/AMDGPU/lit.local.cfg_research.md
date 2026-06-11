# Research: sources/llvm-project/llvm/test/MC/AMDGPU/lit.local.cfg

Source group: `group-006896-9eedc8a52ee9`
Grouped report: `Docs/researches/groups/group-006896-9eedc8a52ee9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/lit.local.cfg`
Local lit configuration for the AMDGPU MC test directory. It adds `%extract-encodings` as a `sed`-based substitution for round-trip encoding tests and marks the directory unsupported when `AMDGPU` is absent from `config.root.targets`. This is glue code between lit and the assembler/disassembler tests, not product logic. Risk is low, but the `sed` extraction depends on stable `llvm-mc -show-encoding` output formatting.
