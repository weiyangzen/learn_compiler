# Research: sources/llvm-project/llvm/lib/Target/X86/X86TargetObjectFile.cpp

Source group: `group-006635-4a0c02457d2a`
Grouped report: `Docs/researches/groups/group-006635-4a0c02457d2a_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86TargetObjectFile.cpp`
- Purpose: implements X86-specific target object file behavior for Mach-O and ELF, mainly around DWARF/personality references, GOTPCREL access, and ELF TLS/debug symbol expressions.
- Important symbols/configuration:
  - `X86_64MachoTargetObjectFile::getTTypeGlobalReference` emits `foo@GOTPCREL+4` for indirect PC-relative DWARF type references.
  - `getCFIPersonalitySymbol` on x86_64 Mach-O returns the symbol directly.
  - `getIndirectSymViaGOTPCRel` has Mach-O and ELF x86_64 specializations; Mach-O adds `+4`, ELF uses raw offset plus constant.
  - `X86ELFTargetObjectFile` constructor sets `PLTRelativeSpecifier = X86::S_PLT`.
  - `getDebugThreadLocalSymbol` returns `S_DTPOFF` for TLS debug references.
- Dependencies:
  - Uses MC-layer expression builders: `MCSymbolRefExpr`, `MCConstantExpr`, `MCBinaryExpr`.
  - Depends on X86-specific MC relocation specifiers (`S_GOTPCREL`, `S_PLT`, `S_DTPOFF`).
- Integration role:
  - Provides target-object-file policy used during assembly/object emission after codegen has selected reference styles.
  - Complements `X86Subtarget` relocation classification by defining the actual MC expressions for some reference forms.
- Risks:
  - GOTPCREL `+4` behavior is format-specific and easy to misuse if generalized beyond Darwin x86_64.
  - Offset composition combines explicit `Offset` and `MCValue` constants; any caller assumptions about one source only would be wrong.
- Study notes:
  - The file is small but ABI-critical; every method maps directly to emitted relocation expressions.
  - Compare Mach-O vs ELF `getIndirectSymViaGOTPCRel` to understand the format-specific offset rule.
