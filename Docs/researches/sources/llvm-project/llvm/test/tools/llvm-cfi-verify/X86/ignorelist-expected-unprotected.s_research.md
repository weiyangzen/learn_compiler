# Research: sources/llvm-project/llvm/test/tools/llvm-cfi-verify/X86/ignorelist-expected-unprotected.s

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/X86/ignorelist-expected-unprotected.s`
Uses the unprotected lineinfo object plus an ignorelist entry `src:*tiny*` so the bad indirect call becomes “Expected Unprotected” instead of a failure. The integration point is ignorelist source-path matching.
