# Research: sources/llvm-project/llvm/test/tools/llvm-cfi-verify/AArch64/unprotected-lineinfo.s

Source group: `group-006995-279afcb62dbd`
Grouped report: `Docs/researches/groups/group-006995-279afcb62dbd_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-cfi-verify/AArch64/unprotected-lineinfo.s`
Unprotected counterpart where `main` performs a raw `blr x8` after selecting `_Z1av` or `_Z1bv`, with only ordinary DWARF line info. It should be flagged as `FAIL_BAD_CONDITIONAL_BRANCH`, so the useful comparison is what logic is missing relative to the protected jump-table form.
