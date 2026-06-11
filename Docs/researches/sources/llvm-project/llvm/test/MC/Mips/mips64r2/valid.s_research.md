# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r2/valid.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r2/valid.s`
Purpose: large positive suite for MIPS64r2, extending base MIPS64 with new r2 instructions and updated legality.
Important symbols/configuration: adds checks for paired-single ops (`add.ps`, `mul.ps`, `pll/plu/pul/puu.ps`), bitfield ops (`dext*`, `dins*`), rotate ops (`drotr*`, `rotr*`), byte/halfword swap/sign-extend (`dsbh/dshd/seb/seh/wsbh`), `di/ei`, `pause`, `jr.hb/jalr.hb`, `synci`, `mfhc1/mthc1`, `rdhwr`.
Dependencies/integration: verifies feature-enabled parsing/encoding, printer `.set push/.set mips32r2/.set pop` around `rdhwr`, and reuse of all base alias/fixup machinery.
Risks: some checks depend on printer implementation details rather than just encoding.
Study notes: best file here for understanding what r2 adds over baseline.
