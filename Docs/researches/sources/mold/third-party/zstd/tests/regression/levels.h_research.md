# Research: sources/mold/third-party/zstd/tests/regression/levels.h

Source group: `group-007454-8c1589769135`
Grouped report: `Docs/researches/groups/group-007454-8c1589769135_research.md`

## `sources/mold/third-party/zstd/tests/regression/levels.h`
Purpose: X-macro manifest of compression levels and row-match-finder combinations that the regression suite should instantiate.

- Requires `LEVEL`, `FAST_LEVEL`, and `ROW_LEVEL` to be defined by the includer; otherwise it hard-errors.
- Enumerates fast levels `1/3/5`, regular levels including `0`, `1`, `3`, `4`, `5`, `6`, `7`, `9`, `13`, `16`, `19`, and row-match-finder cases at levels `5`, `7`, `11`, `12`.
- Comments explain intent: trigger every compression strategy across source sizes, and exercise row-hash modes with different row-entry counts and dictionary strategies.
- Integration role: central manifest consumed by `config.c` for object generation and config list assembly.
- Risks: test coverage depends on this file being kept aligned with zstd strategy transitions; the comment explicitly warns that changing compression-level semantics may require updates.
- Study notes: this file is declarative only; its behavior depends entirely on the current macro definitions at inclusion site.
