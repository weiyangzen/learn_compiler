# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1w.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1w.s`
Purpose: positive MC test for `ldnt1w`. Symbols/config: feature gate is `+sme2` or `+sve2p1`; covers 2-lane and 4-lane lists, register-offset with `lsl #2`, base-only, and signed `mul vl` offsets. Deps/integration: assembler, disassembler, unknown-decoder, and re-encode pipeline are all checked. Risks/study: good reference for how word width changes the shift scale and encoding bytes relative to `ldnt1h`.
