# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips2.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips2.s`
Purpose: extends r6 removal checks to MIPS II-era instructions and branch-likely/trap-immediate forms.
Important symbols/configuration: rejects `bc1fl/bc1tl`, `beql/bnel`, `bgezall/bgezl/bgtzl/blezl/bltzall/bltzl`, HI/LO moves/mults, and trap immediates `teqi/tgei/tgeiu/tlti/tltiu/tnei`.
Dependencies/integration: confirms r6 assembler feature tables no longer admit these mnemonics.
Risks: similar to prior file, only checks generic feature-gating error.
Study notes: together with the MIPS1 invalid file, this defines much of the r6 deprecation surface.
