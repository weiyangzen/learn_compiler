# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyFixupKinds.h

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyFixupKinds.h`
- Purpose: declares Wasm-specific MC fixup kinds.
- Important symbols: `fixup_sleb128_i32`, `fixup_sleb128_i64`, `fixup_uleb128_i32`, `fixup_uleb128_i64`, plus `NumTargetFixupKinds`.
- Integration/risk/study notes: these are the bridge between symbolic MC operands and Wasm relocation/object-writing logic.
