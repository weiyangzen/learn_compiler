# Research: sources/llvm-project/llvm/test/MC/RISCV/zfa-double-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/zfa-double-invalid.s`
Negative feature test for Zfa double-precision instructions when `D` is absent. It covers min/max-with-NaN semantics ops, round/roundnx variants with and without explicit rounding modes, `fcvtmod.w.d`, and quiet compare ops `fltq.d`/`fleq.d`. Integration role is feature gating for the double-precision subset of Zfa. Risk: it assumes `+zfa,+zfh` alone is enough to isolate missing `D`; that is intentional but coupling-sensitive. Study note: this is purely about dependency on the base floating-point width extension, not Zfa syntax itself.
