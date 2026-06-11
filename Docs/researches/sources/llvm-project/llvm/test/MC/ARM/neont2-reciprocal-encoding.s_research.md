# Research: sources/llvm-project/llvm/test/MC/ARM/neont2-reciprocal-encoding.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neont2-reciprocal-encoding.s`
Thumb-2 NEON reciprocal estimate/refinement test for `vrecpe`, `vrecps`, `vrsqrte`, and `vrsqrts`. It covers integer-estimate vs float-estimate forms and `d`/`q` variants. The file’s role is to pin the approximation/refinement opcodes, which are easy to confuse because the mnemonics differ only slightly.
