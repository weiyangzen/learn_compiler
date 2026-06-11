# Research: sources/llvm-project/llvm/tools/llvm-readobj/ObjDumper.cpp

Source group: `group-007215-a9f07bad0efa`
Grouped report: `Docs/researches/groups/group-007215-a9f07bad0efa_research.md`

## `sources/llvm-project/llvm/tools/llvm-readobj/ObjDumper.cpp`
- Purpose: shared implementation for format-agnostic dumping helpers and warning deduplication.
- Key symbols/config: `ObjDumper` constructor installs a unique-warning handler; helpers include `printAsStringList`, `printFileSummary`, `getSectionRefsByNameOrIndex`, `printSectionsAsString`, `printSectionsAsHex`, `maybeDecompress`, and `printOffloading`.
- Integration, risks, study notes: depends on `ObjectFile`, `Archive`, `Decompressor`, `OffloadBundle`, and `ScopedPrinter`; subclasses reuse these helpers instead of reimplementing string/hex dumping. Section indexing is format-sensitive (ELF starts at 0, others at 1), and decompression/content issues are downgraded to warnings rather than hard failures.
