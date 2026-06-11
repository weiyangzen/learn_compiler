# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/umopa-32.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/umopa-32.s`
Positive encoding test for unsigned outer-product accumulate `umopa` into `za?.s`. Like `sumopa-32.s`, it uses baseline `+sme`, `/m` predicates, and byte sources, but fixes a distinct opcode class for unsigned multiplication semantics. Study note: this and the signed/mixed-sign variants together map the SME outer-product opcode matrix.
