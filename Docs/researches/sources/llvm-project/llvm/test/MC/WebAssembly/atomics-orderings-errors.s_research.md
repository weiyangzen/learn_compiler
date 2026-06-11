# Research: sources/llvm-project/llvm/test/MC/WebAssembly/atomics-orderings-errors.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/atomics-orderings-errors.s`
Negative test for memory-ordering operands when `+relaxed-atomics` is absent: `acqrel` and `seqcst` should diagnose as feature-gated. Dependencies are feature checking and ordering-operand parsing. Role is guarding correct gating of newer ordering syntax instead of silently accepting it. Risk is low.
