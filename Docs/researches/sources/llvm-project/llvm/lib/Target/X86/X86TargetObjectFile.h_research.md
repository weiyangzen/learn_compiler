# Research: sources/llvm-project/llvm/lib/Target/X86/X86TargetObjectFile.h

Source group: `group-006635-4a0c02457d2a`
Grouped report: `Docs/researches/groups/group-006635-4a0c02457d2a_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86TargetObjectFile.h`
- Purpose: declares X86 target object-file specializations for Darwin x86_64, generic X86 ELF, and x86_64 ELF.
- Important symbols/configuration:
  - `X86_64MachoTargetObjectFile` overrides DWARF type references, CFI personality symbol emission, and GOTPCREL-based indirect symbol access.
  - `X86ELFTargetObjectFile` customizes PLT-relative specifier and TLS debug symbol emission.
  - `X86_64ELFTargetObjectFile` enables `SupportIndirectSymViaGOTPCRel` and overrides GOTPCREL access.
- Dependencies:
  - Extends `TargetLoweringObjectFileImpl` subclasses from LLVM codegen infrastructure.
- Integration role:
  - Selected by `createTLOF()` in `X86TargetMachine.cpp` based on triple/object format.
  - Encapsulates object-format-specific emission hooks so the rest of the backend can ask through standard TLOF interfaces.
- Risks:
  - Very small API surface, but each override is semantically tied to relocation ABI behavior.
  - Header comments indicate inheritance layering matters: x86_64 ELF intentionally defers common logic to `X86ELFTargetObjectFile`.
- Study notes:
  - Read together with the `.cpp`; the header mainly shows the specialization boundaries and which behaviors differ per format/bitness.
