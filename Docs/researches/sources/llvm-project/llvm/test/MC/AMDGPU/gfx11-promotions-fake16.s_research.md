# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11-promotions-fake16.s

Source group: `group-006760-ce75bbdc6756`
Grouped report: `Docs/researches/groups/group-006760-ce75bbdc6756_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11-promotions-fake16.s`
Promotion/alias test for `gfx1100` with `-real-true16`, showing when omitted suffixes stay compact, when modifiers force `_e64`/`_e64_dpp`, and when explicit suffixes are accepted without changing encoding. Important symbols are the fake16 operand forms without `.l/.h`, DPP modifiers, VOPC destination choices (`s5`, `vcc_lo`, implicit `vcc_lo`), and matching encodings under `llvm-mc -show-encoding`; this file documents assembler promotion policy, with risk concentrated in fake16-vs-true16 divergence.
