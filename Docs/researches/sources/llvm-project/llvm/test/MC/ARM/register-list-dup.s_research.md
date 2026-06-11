# Research: sources/llvm-project/llvm/test/MC/ARM/register-list-dup.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/register-list-dup.s`
Diagnostic test for duplicate-register warnings and ordering/contiguity errors in register-list parsing, especially for `clrm` and `vscclrm`. It covers duplicates in explicit lists and ranges, plus more complex vector predicate register-list rules involving `vpr`, `q2`, and `d4/d5`. Integration role is parser-side register-list normalization and source-pointer accuracy.
