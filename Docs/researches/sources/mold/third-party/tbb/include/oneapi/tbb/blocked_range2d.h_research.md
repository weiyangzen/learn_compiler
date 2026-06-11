# Research: sources/mold/third-party/tbb/include/oneapi/tbb/blocked_range2d.h

Source group: `group-007399-430d426cc0e4`
Grouped report: `Docs/researches/groups/group-007399-430d426cc0e4_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/blocked_range2d.h`
- Purpose: 2D Range-concept wrapper over row and column `blocked_range`s.
- Important symbols: `blocked_range2d<RowValue, ColValue>`; `rows()`, `cols()`, `empty()`, `is_divisible()`, `do_split`.
- Dependencies: `blocked_range.h`, `_range_common.h`, `_config.h`, `_namespace_injection.h`.
- Integration role: supports tiled 2D iteration spaces for algorithms like matrix/image processing.
- Risks: split heuristic is simple aspect-ratio-by-grainsize comparison; there is no explicit CTAD or advanced constructor logic here.
- Study notes: the split mutates either `my_rows.my_begin` or `my_cols.my_begin` through friendship with `blocked_range`.
