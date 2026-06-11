# Research: sources/mold/src/mold.h

Source group: `group-007380-f6ec1af6feeb`
Grouped report: `Docs/researches/groups/group-007380-f6ec1af6feeb_research.md`

## `sources/mold/src/mold.h`
- Purpose: central header defining the linker’s core types, platform abstractions, target-generic interfaces, and many inline implementations.
- Important symbols/configuration: major types include `Context`, `MappedFile`, `InputFile`, `ObjectFile`, `SharedFile`, `InputSection`, `Chunk`, `OutputSection`, `Symbol`, `MergedSection`, `Thunk`, `ReaderContext`, plus large `Context::arg` option state. Enumerations such as `FileType`, `UnresolvedKind`, `BsymbolicKind`, `CetReportKind`, `ShuffleSectionsKind` drive cross-file behavior.
- Dependencies: pulls in `lib.h`, `elf.h`, TBB concurrency types, OS headers, and declares virtually every pass entry point (`resolve_symbols`, `scan_relocations`, `set_osec_offsets`, etc.) implemented across the repo subset.
- Integration role: this is the ABI of the mold core. Most `.cc` files in the subset depend on it for shared data layout and pass contracts. `Context` acts as the mutable state carrier across the entire link.
- Risks: `Context::arg` is extremely stateful; many passes implicitly depend on earlier mutations. `Symbol::origin` pointer tagging requires 4-byte alignment guarantees and careful type discipline. Numerous inline methods encode subtle ABI behavior (`get_addr`, copy relocations, canonical PLT, TLS rules, `.eh_frame` special-casing), so bugs here propagate widely.
- Study notes: study `Context`, `Symbol`, `InputSection`, and `OutputSection` first. The inline `Symbol::get_addr` logic explains many later relocation/output decisions. Comments are unusually rich and often document ABI rationale, not just mechanics.
