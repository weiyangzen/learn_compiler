# Research: sources/llvm-project/llvm/test/MC/ARM/cmp-immediate-fixup-error.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/cmp-immediate-fixup-error.s`
- Purpose: negative relocatable-expression test for `cmp` immediate folding with an undefined symbol inside a shifted subtraction.
- Important symbols/config: `cmp r0, #(l1 - unknownLabel + 4) >> 2`; expects `error: expected relocatable expression`.
- Dependencies/integration: tests MC expression classification before encoding an ARM immediate.
- Risks/study notes: specifically targets non-relocatable arithmetic after combining undefined-symbol subtraction with shift; useful for diagnosing fixup-folding guardrails.
