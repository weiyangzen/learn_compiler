# Research: sources/llvm-project/llvm/test/MC/VE/VSFA.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VSFA.s`
Tests `vsfa`, a mixed vector/scalar address/arithmetic op with vector inputs, scalar register or parenthesized literal control, and optional mask. Dependencies are mixed operand grammar and high-arity vector encoding. Role is pinning one of the more syntax-heavy VE vector instructions. Study note: the optional fifth operand `%vm11` is the mask.
