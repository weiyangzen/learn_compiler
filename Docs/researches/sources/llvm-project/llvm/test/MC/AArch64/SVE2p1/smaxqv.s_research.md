# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/smaxqv.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/smaxqv.s`
Purpose: positive encoding coverage for `smaxqv` on all element widths. Symbols/config: enabled by `+sme2p1` or `+sve2p1`; destination is `vN.16b/8h/4s/2d`, source is matching `zN`. Deps/integration: checks opcode selection across widths and feature gating. Risks/study: compare with `sminqv.s`/`umaxqv.s`/`uminqv.s` to see the small opcode-byte deltas.
