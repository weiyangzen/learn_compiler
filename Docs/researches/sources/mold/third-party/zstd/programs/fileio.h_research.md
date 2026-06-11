# Research: sources/mold/third-party/zstd/programs/fileio.h

Source group: `group-007448-65a0c6593dba`
Grouped report: `Docs/researches/groups/group-007448-65a0c6593dba_research.md`

## `sources/mold/third-party/zstd/programs/fileio.h`
- Purpose: exported API for file-based compression/decompression/listing and runtime preference management.
- Important symbols/configuration: declares special pseudo-filenames (`stdinmark`, `stdoutmark`, `nulmark`), canonical suffixes for zstd/gzip/xz/lzma/lz4, preference setters for almost every CLI/runtime option, and single-/multi-file operation entrypoints.
- Dependencies: depends on `fileio_types.h`, `util.h` for `FileNamesTable`, and static-linking-only zstd declarations.
- Integration role: stable surface used by CLI argument parsing code to configure and invoke `fileio.c`.
- Risks: API exposes many mutating setters rather than immutable configs, so correctness depends on caller sequencing; the pseudo-filename markers are implementation-specific magic constants that must be used consistently.
- Study notes: this header cleanly separates policy setup (`FIO_set*`) from execution (`FIO_compress*`, `FIO_decompress*`, `FIO_listMultipleFiles`).
