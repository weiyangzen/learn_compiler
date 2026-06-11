# Research: sources/llvm-project/llvm/unittests/Support/TarWriterTest.cpp

Source group: `group-007261-6340bf4fa552`
Grouped report: `Docs/researches/groups/group-007261-6340bf4fa552_research.md`

## `sources/llvm-project/llvm/unittests/Support/TarWriterTest.cpp`
- Purpose: validates `llvm::TarWriter` output structure, especially ustar header fields, long-path handling, PAX fallback, archive sizing, and duplicate suppression.
- Important symbols: local `UstarHeader` mirrors on-disk tar header layout; helpers `createTar` and `createUstar` create an archive and reinterpret its first 512 bytes as that struct.
- Coverage highlights: `Magic`/`Version`/`Name`/`Size` basics; prefix/name splitting for long filenames; empty prefix/name when ustar cannot encode the path; PAX extended header generation for very long names; final archive sizes for one file, two distinct files, and duplicate append attempts.
- Dependencies: `TarWriter.h`, `FileSystem.h`, `MemoryBuffer.h`, `llvm::unittest::TempFile`, `gtest`.
- Integration role: serves as an ABI-format regression test for tar archives emitted by LLVM tooling.
- Risks/study notes: `reinterpret_cast` into `UstarHeader` assumes test/compiler packing matches tar header layout; tests mostly validate header text and archive size, not checksum or full content block semantics; duplicate behavior is dedup-by-path in visible tests.
