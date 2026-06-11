# Research: sources/mold/third-party/zstd/programs/dibio.c

Source group: `group-007448-65a0c6593dba`
Grouped report: `Docs/researches/groups/group-007448-65a0c6593dba_research.md`

## `sources/mold/third-party/zstd/programs/dibio.c`
- Purpose: dictionary-builder I/O and training orchestration for zstd dictionaries from sample files.
- Important symbols/configuration: `DiB_loadFiles()` loads whole files or fixed-size chunks as training samples; `DiB_shuffle()` randomizes file order to reduce locality bias when memory limits truncate the sample set; `DiB_fileStats()` computes sample counts and load size; `DiB_trainFromFiles()` selects legacy / cover / fastCover training APIs, enforces memory/sample-count constraints, optionally optimizes parameters, and writes the resulting dictionary.
- Dependencies: uses `util.h` for file sizing, `timefn.h` for throttled display, `../lib/zdict.h` training APIs via `dibio.h`, and `zstd_errors.h` for error reporting.
- Integration role: this is the CLI-facing glue between filesystem samples and `ZDICT_*` training entrypoints.
- Risks: hard-fails with `exit()` via `EXM_THROW`, so not reusable as a library component; shuffling mutates the caller’s filename table in place; training rejects very small sample sets and truncates large samples to `SAMPLESIZE_MAX`, which can surprise callers if they expect full-file training.
- Study notes: the important control decisions are memory budgeting (`MEMMULT`/`COVER_MEMMULT`/`FASTCOVER_MEMMULT`) and the sample-loading model; the actual training algorithm lives in libzstd, not here.
