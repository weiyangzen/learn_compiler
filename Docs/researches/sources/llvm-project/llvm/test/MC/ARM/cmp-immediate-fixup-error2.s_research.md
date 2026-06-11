# Research: sources/llvm-project/llvm/test/MC/ARM/cmp-immediate-fixup-error2.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/cmp-immediate-fixup-error2.s`
- Purpose: tighter negative test for undefined symbol subtraction in `cmp` immediate expressions.
- Important symbols/config: `cmp r0, #(l1 - unknownLabel)`; expects `symbol 'unknownLabel' can not be undefined in a subtraction expression`.
- Dependencies/integration: checks earlier-stage symbol-resolution diagnostics than the previous file.
- Risks/study notes: complements the first error test by separating pure subtraction invalidity from later “relocatable expression” rejection.
