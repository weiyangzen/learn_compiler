# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/strip-chained-fixups.yaml

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/MachO/Inputs/strip-chained-fixups.yaml`
- Purpose: Mach-O executable fixture with modern `LC_DYLD_CHAINED_FIXUPS` and `LC_DYLD_EXPORTS_TRIE`, used to validate stripping or copying when chained fixups exist instead of classic rebasing/binding tables. The payload is compact: small text, unwind info, linkedit, and two symbols.
- Dependencies/integration/risk/study notes: The key commands are `LC_DYLD_CHAINED_FIXUPS`, `LC_DYLD_EXPORTS_TRIE`, `LC_SYMTAB`, and `LC_DYSYMTAB`. Integration risk is that tools written for older dyld metadata can damage or ignore chained-fixup layout.
