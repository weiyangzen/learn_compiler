# Research: sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZELFObjectWriter.cpp

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/MCTargetDesc/SystemZELFObjectWriter.cpp`
Purpose: maps SystemZ fixups and target specifiers to ELF relocation types.

Important symbols/configuration: `SystemZELFObjectWriter` is 64-bit, ELF `EM_S390`, with addends. `getAbsoluteReloc` and `getPCRelReloc` map `FK_Data_*` and `SystemZ::FK_390_*` fixups to `R_390_*` relocations. `getRelocType` also interprets target specifiers like `S_NTPOFF`, `S_TLSGD`, `S_TLSLDM`, `S_GOT`, `S_PLT`, marks TLS symbols as `STT_TLS`, and selects specialized relocations like `R_390_TLS_GDCALL` or `R_390_GOTENT`. `needsRelocateWithSymbol` forces symbol-based relocation for `@GOT` and `@PLT`.

Dependencies/integration: depends on `SystemZMCFixups.h`, `SystemZMCTargetDesc.h`, ELF definitions, and MC fixup/specifier machinery. This is the ABI-critical mapping between assembler expressions and linker relocations.

Risks: relocation selection is highly format-sensitive; wrong fixup/specifier combinations call `reportError`. Several paths intentionally support only narrow forms, e.g. PC-relative GOT access or TLS call relocations, so missing cases would fail assembly rather than degrade.

Study notes: this is the definitive relocation semantics file for SystemZ ELF in the provided subset.
