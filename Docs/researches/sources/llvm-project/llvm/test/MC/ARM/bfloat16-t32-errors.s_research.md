# Research: sources/llvm-project/llvm/test/MC/ARM/bfloat16-t32-errors.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/bfloat16-t32-errors.s`
- Purpose: negative Thumb BF16 coverage when `thumbv8` lacks `+bf16`.
- Important symbols/config: checks the same BF16 families as the A32 error file but in T32 syntax; unconditional vector ops produce hard “instruction requires” errors, while conditional scalar converts are matched as notes in the shown diagnostic stream.
- Dependencies/integration: verifies Thumb feature gating and conditional-instruction diagnostic behavior under the T32 parser.
- Risks/study notes: the note-style expectations for `vcvtbeq`/`vcvttne` imply matcher ambiguity or predication-specific fallback; this is fragile if diagnostic prioritization changes.
