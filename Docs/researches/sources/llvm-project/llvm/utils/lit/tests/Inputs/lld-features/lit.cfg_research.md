# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/lld-features/lit.cfg

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/lld-features/lit.cfg`
`ShTest` suite that initializes `lit.llvm`, prepends the current directory to `PATH`, and calls `lit.llvm.llvm_config.use_lld(use_installed=True)`. Important symbols are `config.llvm_tools_dir = ""`, `curdir`, and the Windows/Linux comment explaining paired `.exe`/non-`.exe` dummy files. Integration role is feature detection for LLD variants via `use_lld`. Risk/study note: behavior is path-sensitive and assumes dummy tool filenames in the directory are sufficient.
