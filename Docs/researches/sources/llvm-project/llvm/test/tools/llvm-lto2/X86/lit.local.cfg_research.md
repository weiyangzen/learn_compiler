# Research: sources/llvm-project/llvm/test/tools/llvm-lto2/X86/lit.local.cfg

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-lto2/X86/lit.local.cfg`
Purpose: X86-only gate for `llvm-lto2` tests in this subtree. It sets `config.unsupported = True` when the X86 backend is absent. Integration role: prevents target-specific LTO tests from running in unsupported builds. Risk/study note: like similar configs, it assumes the whole subtree depends on X86.
