# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-altnzcv.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-altnzcv.s`
Feature test for alternate NZCV flag instructions `xaflag` and `axflag`. It accepts them under either `+v8.5a` or explicit `+altnzcv` and requires `altnzcv` otherwise. Study note: despite the `NOALTFP` prefix name, this file is strictly about condition-flag state selection.
