# Research: sources/llvm-project/llvm/tools/llvm-objdump/llvm-objdump.h

Source group: `group-007209-cde532ee582c`
Grouped report: `Docs/researches/groups/group-007209-cde532ee582c_research.md`

## `sources/llvm-project/llvm/tools/llvm-objdump/llvm-objdump.h`
- Public interface for `llvm-objdump` dumper implementations and shared CLI state. It centralizes global option variables, dumper factory functions, error/report helpers, and section / symbol printing entry points.
- Important symbols: `DebugFormat`, `ColorOutput`, the many `extern` option flags (`Disassemble`, `Relocations`, `SectionHeaders`, `TripleName`, etc.), `FoundSectionSet`, and base class `objdump::Dumper`. `Dumper` owns the target `ObjectFile`, a warning de-dup set, and virtual hooks like `printPrivateHeaders()`.
- Dependencies are LLVM object/disassembly/debug abstractions: `ObjectFile`, `Archive`, `MCDisassembler`, `MCSubtargetInfo`, `DIContext`, formatted streams. Factory functions split per object format: COFF, ELF, Mach-O, Wasm, XCOFF, DXContainer.
- Integration role: this header is the contract between command-line handling / main driver code and format-specific dumper implementations. Helpers like `ToolSectionFilter`, `createSymbolInfo`, `printRawData`, and `unwrapOrError` support most output paths.
- Risks / study notes: pervasive `extern` globals imply process-wide mutable state and make reuse/testing harder. `unwrapOrError` is intentionally fatal via `reportError`; callers must treat `Expected` failure as non-recoverable.
