# Research: sources/mold/third-party/zstd/tests/datagencli.c

Source group: `group-007450-0e6ae7bd1d53`
Grouped report: `Docs/researches/groups/group-007450-0e6ae7bd1d53_research.md`

## `sources/mold/third-party/zstd/tests/datagencli.c`
- Purpose: standalone test-data generator CLI for compressible or lorem-style output on stdout.
- Key symbols/config: size macros (`KB/MB/GB`), defaults (`SIZE_DEFAULT`, `SEED_DEFAULT`, `COMPRESSIBILITY_DEFAULT`), `usage()`, and `main()` option parser for `-g`, `-s`, `-P`, hidden `-L`, and `-v`.
- Dependencies/integration: calls `RDG_genStdout()` from `datagen.h` for controlled compressibility and `LOREM_genOut()` from `loremOut.h` for default data; used by higher-level test tooling via `DATAGEN_BIN`.
- Risks/study notes: parser is hand-rolled and permissive; hidden `-L` changes literal distribution only on the `RDG_genStdout()` path; default mode switches to lorem text unless `-P` was supplied.
