# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyAsmBackend.cpp

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyAsmBackend.cpp`
- Purpose: Wasm `MCAsmBackend` implementation for fixup metadata, nop emission, and object-writer creation.
- Important logic: `getFixupKind` maps textual relocation names from `WasmRelocs.def`, `getFixupKindInfo` defines four custom LEB fixups, `applyFixup` records relocations for unresolved values and ORs the encoded bytes into the fragment, `writeNopData` emits opcode `Nop`.
- Integration/risk/study notes: depends on `MCWasmObjectWriter` and Wasm fixup kinds; fixups are treated as padded byte fields with no special flags, and overflow/range validation is not visible here.
