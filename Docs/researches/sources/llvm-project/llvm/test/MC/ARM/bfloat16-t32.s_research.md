# Research: sources/llvm-project/llvm/test/MC/ARM/bfloat16-t32.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/bfloat16-t32.s`
- Purpose: positive Thumb BF16 encoding checks for scalar BF16 conversion forms in `thumbv8`.
- Important symbols/config: enabled with `+bf16,+neon` or `+v8.6a`; tests `vcvt.bf16.f32 d1, q3` plus predicated scalar forms inside explicit `it eq` / `it ne` blocks.
- Dependencies/integration: focuses on Thumb encoding byte order and IT-block compatibility for BF16 conversion instructions.
- Risks/study notes: narrower than the A32 positive file; notably it does not cover Thumb BF16 vector dot/matrix forms, so failures there would be caught elsewhere.
