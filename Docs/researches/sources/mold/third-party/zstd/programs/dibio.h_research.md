# Research: sources/mold/third-party/zstd/programs/dibio.h

Source group: `group-007448-65a0c6593dba`
Grouped report: `Docs/researches/groups/group-007448-65a0c6593dba_research.md`

## `sources/mold/third-party/zstd/programs/dibio.h`
- Purpose: public declaration for dictionary training from files.
- Important symbols/configuration: `DiB_trainFromFiles()` accepts output path, max dictionary size, input file list, chunking size, one of three parameter structs (`legacy`, `cover`, `fastCover`), an optimization flag, and a manual memory limit.
- Dependencies: includes static-linking-only `../lib/zdict.h`.
- Integration role: the CLI or higher-level tools call this one function to drive dictionary training; implementation details remain hidden in `dibio.c`.
- Risks: header explicitly documents single-threaded/console-style behavior with `exit()` and stderr printing; this is not a safe generic library API.
- Study notes: the signature shows mutually exclusive training modes encoded by nullable parameter pointers rather than a tagged union.
