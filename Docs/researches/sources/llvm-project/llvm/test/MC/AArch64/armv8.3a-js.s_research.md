# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-js.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-js.s`
- Purpose: tests JavaScript conversion instruction `fjcvtzs`.
- Important symbols/configuration: accepted with `+v8.3a` or `+jsconv`; rejected with no feature, and with `+jsconv,-fp-armv8` the diagnostic must mention both `fp-armv8 jsconv`.
- Dependencies: composite feature requirements for floating-point plus JS conversion.
- Integration role: guards multi-feature requirement reporting and exact encoding of the single instruction.
- Risks: tiny file, but useful because composite feature diagnostics often regress.
- Study notes: `fjcvtzs w0, d0` is the only instruction covered; it is a pure gating test plus one encoding.
