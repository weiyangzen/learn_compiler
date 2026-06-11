# Research: sources/llvm-project/llvm/test/MC/ARM/neon-shift-encoding.s

Source group: `group-006908-315ad755b6f6`
Grouped report: `Docs/researches/groups/group-006908-315ad755b6f6_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-shift-encoding.s`
Purpose: comprehensive shift-operations test covering variable and immediate shifts (`vshl`, `vshr`, `vrshl`, `vrshr`), shift-accumulate/insert forms (`vsra`, `vsri`, `vsli`), widening shifts (`vshll`), narrowing shifts (`vshrn`, `vrshrn`, `vqrshrn`), and multiple 2-operand alias forms. Important symbols/config: `RUN` uses Cortex-A8 ARM triple; labels are irrelevant except as assembly context. Dependencies/integration: this file heavily exercises parser normalization, especially omitted-destination syntax like `vshr.u8 d16, #7` and two-operand variable shift forms that canonicalize to explicit destination reuse. Risks/study notes: likely a high-value regression file because many ARM NEON shift syntaxes are alias-heavy and immediate encoding is width-sensitive; there are no negative cases for illegal shift counts.
