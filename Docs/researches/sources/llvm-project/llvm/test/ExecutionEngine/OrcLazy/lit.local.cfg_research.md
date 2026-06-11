# Research: sources/llvm-project/llvm/test/ExecutionEngine/OrcLazy/lit.local.cfg

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/OrcLazy/lit.local.cfg`
Purpose: host-arch and Windows gating for OrcLazy tests. It permits a fixed set of host arch strings and disables the suite on `win32` because COFF rtld is known-broken. Integration role: execution-environment filtering. Risk: host-arch naming assumptions.
