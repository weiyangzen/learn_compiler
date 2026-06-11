# Research: sources/llvm-project/llvm/test/MC/VE/VSLD.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VSLD.s`
Vector shift-left-double `vsld` taking a vector pair `(%v22, %v23)` plus scalar/immediate count and optional mask. Dependencies are special paired-vector operand syntax and mask encoding. Role is a valuable parser test for unusual tuple-like vector operands. Study note: the parenthesized vector pair is the main feature here.
