# Research: sources/llvm-project/llvm/test/MC/RISCV/Relocations/align-after-relax.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/Relocations/align-after-relax.s`
Purpose: tests that `.balign` after linker-relaxable code still gets `R_RISCV_ALIGN`, and that subsection ordering can conservatively affect relaxability. Important symbols are `_start`, `l0`, `l2`, and optional `LATE`; options `+c,+relax` and `.option norelax` deliberately interact. Integration role: validates MC fragment bookkeeping for alignment relocations across subsections and `.org`. Risk/study note: this is about section-fragment state, not instruction semantics; the `CHECK0` case shows behavior before the late subsection is introduced.
