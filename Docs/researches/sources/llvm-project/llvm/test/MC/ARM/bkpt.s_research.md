# Research: sources/llvm-project/llvm/test/MC/ARM/bkpt.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/bkpt.s`
- Purpose: verifies default immediate printing for `bkpt` in both Thumb and ARM syntax modes.
- Important symbols/config: `-filetype asm`; symbols `thumb_default_bkpt`, `normal_bkpt`, `arm_default_bkpt`; checks bare `bkpt` canonicalizes to `bkpt #0`.
- Dependencies/integration: covers assembly-to-assembly printing rather than object encoding.
- Risks/study notes: small but useful alias/canonicalization regression; it ensures default immediates are preserved consistently across instruction sets.
