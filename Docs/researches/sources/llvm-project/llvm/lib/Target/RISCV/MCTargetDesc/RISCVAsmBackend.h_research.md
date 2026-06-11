# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVAsmBackend.h

Source group: `group-006560-2d8baafa936b`
Grouped report: `Docs/researches/groups/group-006560-2d8baafa936b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVAsmBackend.h`
- Purpose: declaration of the RISC-V assembler backend.
- Important symbols: `RISCVAsmBackend` state (`STI`, `OSABI`, `Is64Bit`, `TargetOptions`, `PCRelTemp`, `VendorSymbols`) and overrides for fixup evaluation/application, relocation emission, relaxation, DWARF/LEB handling, NOP writing, and object-writer creation.
- Dependencies: MC backend APIs plus RISC-V base/fixup descriptors.
- Integration role: defines the shared base for ELF and Darwin RISC-V asm backends; Darwin specializes relocation behavior in the `.cpp`.
- Risks: `VendorSymbols` and `PCRelTemp` show backend-local mutable state, so backend methods depend on careful fragment/symbol lifetime assumptions.
- Study notes: the header usefully groups responsibilities: fixups/relocs, relaxation, DWARF helpers, object writing.
