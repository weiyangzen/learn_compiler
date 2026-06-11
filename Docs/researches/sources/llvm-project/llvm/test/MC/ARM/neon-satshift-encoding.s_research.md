# Research: sources/llvm-project/llvm/test/MC/ARM/neon-satshift-encoding.s

Source group: `group-006908-315ad755b6f6`
Grouped report: `Docs/researches/groups/group-006908-315ad755b6f6_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/neon-satshift-encoding.s`
Purpose: broad encoding coverage for saturating shift families: register-controlled and immediate `vqshl`, signed-to-unsigned `vqshlu`, rounded saturating shifts `vqrshl`, and saturating narrowing variants `vqshrn`, `vqshrun`, `vqrshrn`, `vqrshrun`. Important symbols/config: single `RUN`; checks span signed/unsigned, `d`/`q`, immediate maxima per lane width, and narrowing from `q` to `d`. Dependencies/integration: stresses immediate-range encoding, opcode selection for saturation vs rounding, and narrowing datapath forms. Risks/study notes: one of the more coverage-dense files; it is strong on boundary immediates but does not explicitly test out-of-range failures.
