# Research: sources/mold/third-party/zlib/contrib/puff/pufftest.c

Source group: `group-007429-21cbe83dc556`
Grouped report: `Docs/researches/groups/group-007429-21cbe83dc556_research.md`

## `sources/mold/third-party/zlib/contrib/puff/pufftest.c`
- Purpose: CLI example/test driver for `puff()`, including scan-only mode, optional output emission, and deliberate undersized-output failure mode.
- Important symbols: `bythirds()` growth heuristic, `load()` for whole-file/stdin ingestion, and `main()` argument handling for `-w`, `-f`, and numeric skip offsets.
- Dependencies/config: depends on `puff.h`, stdio/stdlib, and on Windows switches stdout to binary via `SET_BINARY_MODE`.
- Integration role: demonstrates the intended two-pass usage of `puff()` by first scanning for output size and then optionally allocating/outputting decompressed bytes.
- Risks: `while (arg = *++argv, --argc)` relies on comma-expression idiom; second `puff()` call ignores its return value; whole-input buffering is simple but not suitable for large streams.
- Study notes: useful for understanding `puff()` contract details, especially that successful scan mode returns actual decompressed length through `destlen`.
