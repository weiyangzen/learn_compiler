# Research: sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-cond-darwin.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/ldr-pseudo-cond-darwin.s`
Purpose: Darwin-specific test that `ldr =imm` pseudo-op preserves condition codes and can optimize to conditional `mov`/`movw`. Important symbols are sections `__TEXT,a/b/d`, labels `f0`..`f2`, IT blocks, and emitted temporary labels `Ltmp*`. Integration role is conditional pseudo-instruction lowering plus Mach-O constant-pool formatting; study note: compare with the ELF twin for syntax differences only.
