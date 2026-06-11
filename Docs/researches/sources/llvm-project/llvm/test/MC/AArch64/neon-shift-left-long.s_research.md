# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-shift-left-long.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-shift-left-long.s`
Purpose: tests widening left shifts `sshll/sshll2` and `ushll/ushll2` with immediate counts. Important symbols are first-half vs second-half forms (`...2`) and the widening arrangement ladder `b->h`, `h->s`, `s->d`; config is `+neon`. Integration role is coverage for widening immediate shifts, later aliased by `sxtl` when the shift is zero. Study note: this file is the direct semantic foundation for understanding `sxtl`/`uxtl`-style aliases.
