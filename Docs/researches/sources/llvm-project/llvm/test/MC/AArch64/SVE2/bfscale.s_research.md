# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/bfscale.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/bfscale.s`
Positive test for `bfscale z?.h, p?/m, z?.h, z?.h`, including disassemble/reassemble round-tripping and legal MOVPRFX pairing. Important configuration is `+sve,+sve-bfscale` rather than generic SVE2; study this file for extension-specific predicated arithmetic syntax.
