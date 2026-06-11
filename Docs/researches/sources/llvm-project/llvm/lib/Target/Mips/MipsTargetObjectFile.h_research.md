# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsTargetObjectFile.h

Source group: `group-006540-d250497f2e3f`
Grouped report: `Docs/researches/groups/group-006540-d250497f2e3f_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsTargetObjectFile.h`
- Purpose: declares the MIPS-specific `TargetLoweringObjectFileELF` subclass.
- Important symbols/config: stores cached small-data / small-bss `MCSection*` and a `MipsTargetMachine*`; exposes global/constant small-section queries and overrides section selection and TLS debug symbol emission.
- Dependencies/integration: header bridge between target machine/subtarget policy and ELF object layout code.
- Risks/study notes: this API is intentionally narrow; most real behavior is in the `.cpp`, especially the private `IsGlobalInSmallSectionImpl`.
