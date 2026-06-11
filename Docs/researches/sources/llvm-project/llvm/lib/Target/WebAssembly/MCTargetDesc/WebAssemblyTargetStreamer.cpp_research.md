# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyTargetStreamer.cpp

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyTargetStreamer.cpp`
- Purpose: implements target-specific asm/object streamer hooks for Wasm directives.
- Important logic: asm streamer prints `.local`, `.functype`, `.globaltype`, `.tabletype`, `.tagtype`, import/export directives, and `.indidx`; wasm-object streamer encodes grouped locals as vec-of-local-entries and leaves `.indidx` unimplemented.
- Integration/risk/study notes: depends on `MCSymbolWasm` and type utilities; binary output only implements the pieces needed for object emission here, while many symbolic declarations are no-ops in the wasm streamer.
