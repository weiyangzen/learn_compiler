# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCTargetObjectFile.cpp

Source group: `group-006557-bf1fc6c4b3a6`
Grouped report: `Docs/researches/groups/group-006557-bf1fc6c4b3a6_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCTargetObjectFile.cpp`
- Purpose: PPC64 Linux ELF object-file customization, mainly around section selection and TLS debug expressions.
- Important symbols/config: `SelectSectionForGlobal` redirects some read-only constants with dynamic relocations to `ReadOnlyWithRel`; `getDebugThreadLocalSymbol` emits `DTPREL + 0x8000` as the debug TLS expression.
- Dependencies/integration: extends `TargetLoweringObjectFileELF`, uses PPC relocation variant `PPC::S_DTPREL`, and is selected by `createTLOF` in `PPCTargetMachine`.
- Risks/study notes: the section-selection logic is specifically about PPC64 SVR4 function descriptors in shared libraries; changing it without ABI context can break copy reloc/dynamic reloc behavior for function pointers.
