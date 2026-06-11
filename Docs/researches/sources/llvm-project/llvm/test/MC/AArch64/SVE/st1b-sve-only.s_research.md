# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st1b-sve-only.s

Source group: `group-006734-8efbb228ad4d`
Grouped report: `Docs/researches/groups/group-006734-8efbb228ad4d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1b-sve-only.s`
Positive `st1b` coverage for forms illegal in streaming mode; `RUN` expects success only under `+sve`, not bare or `+sme`, and exercises scalar+vector addressing (`uxtw/sxtw`, with or without explicit shift) plus vector-base addressing forms. Integration role is feature-gate separation between SVE and SME for a subset of addressing modes.
