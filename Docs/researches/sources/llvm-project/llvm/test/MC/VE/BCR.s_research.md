# Research: sources/llvm-project/llvm/test/MC/VE/BCR.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/BCR.s`
Immediate-PC branch family (`br.*`) with compare-against-register or immediate operands and condition variants. It validates encoding of displacement, condition subtype, and alternate operand ordering (`%s20, 0, -224` vs `23, %s20, -224`). Risk/study note: these are ABI-relevant control-flow encodings but do not test relocation-based symbolic branches.
