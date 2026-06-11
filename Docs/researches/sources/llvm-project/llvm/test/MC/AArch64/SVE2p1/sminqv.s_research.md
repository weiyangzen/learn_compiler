# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sminqv.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/sminqv.s`
Purpose: positive encoding coverage for `sminqv`. Symbols/config: same operand matrix as `smaxqv.s`, with feature gate `+sme2p1` or `+sve2p1`. Deps/integration: encode/decode regression for the signed-min reduction table. Risks/study: opcode bytes differ slightly from `smaxqv`; good comparative study file.
