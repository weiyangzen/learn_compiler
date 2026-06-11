# Research: sources/llvm-project/llvm/test/MC/VE/FADD.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/FADD.s`
Floating add family for scalar VE: `fadd.d`, `fadd.s`, plus quad `fadd.q`, with mixed register/immediate/parenthesized-source forms. Role is pinning FP arithmetic opcode selection across precisions. Study note: the quad form uses a different destination register in checks, making width-specific register-field handling visible.
