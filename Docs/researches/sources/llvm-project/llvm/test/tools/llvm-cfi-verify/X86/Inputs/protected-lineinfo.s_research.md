# Research: sources/llvm-project/llvm/test/tools/llvm-cfi-verify/X86/Inputs/protected-lineinfo.s

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/X86/Inputs/protected-lineinfo.s`
Protected x86_64 CFI assembly with a validated indirect `callq *%rax` guarded by range checks against `.L.cfi.jumptable`; `_Z1av` and `_Z1bv` alias jump-table slots. It is the canonical protected input reused by several higher-level tests.
