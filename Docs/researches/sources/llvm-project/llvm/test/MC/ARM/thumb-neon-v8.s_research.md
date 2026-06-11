# Research: sources/llvm-project/llvm/test/MC/ARM/thumb-neon-v8.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb-neon-v8.s`
Purpose: validates Thumbv8 NEON encodings for ARMv8 floating-point min/max, rounding, and conversion instructions plus alias spellings like `vrint*.f32.f32`. Important coverage includes scalar/vector `d` and `q` register forms and round-to-integer variants (`vrintn/x/a/z/m/p`). Study note: the file is mostly about parser normalization and exact opcode bytes, not diagnostics.
