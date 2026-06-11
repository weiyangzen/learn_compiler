# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st1h-sve-only.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1h-sve-only.s`
Positive/negative coverage for `st1h` forms that are valid only with `+sve`, not in streaming-only `+sme`; `RUN` lines check assembly, encoding bytes, objdump round-trip, missing-feature diagnostics, and `<unknown>` disassembly with `-mattr=-sve`. Important visible variants are scalar+vector address modes (`uxtw|sxtw`, optional `#1`, `lsl #1` for `.d`) and vector-base immediate forms, so this file’s integration role is feature gating and non-streaming legality rather than generic parsing.
