# Research: sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchAsmBackend.h

Source group: `group-006524-1b54ba144e7d`
Grouped report: `Docs/researches/groups/group-006524-1b54ba144e7d_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchAsmBackend.h`
Purpose: declares the LoongArch MC assembler backend and its relaxation/relocation helpers.
Important symbols/configuration: stores `STI`, `OSABI`, `Is64Bit`, target options, section-to-align-marker map, and a temporary symbol used for PC-relative resolution checks.
Dependencies: MC backend interfaces, LoongArch base/fixup/MC target headers.
Integration role: defines the backend API surface consumed by the MC layer and object writer creation path.
Risks: stateful helpers like `SecToAlignSym` and `PCRelTemp` are essential to correct relaxation behavior; misuse would affect emitted relocations.
Study notes: the header makes it clear that alignment relaxation and relocation insertion are first-class responsibilities of this backend, not separate passes.
