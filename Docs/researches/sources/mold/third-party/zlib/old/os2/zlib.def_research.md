# Research: sources/mold/third-party/zlib/old/os2/zlib.def

Source group: `group-007431-7b2bcbae26f1`
Grouped report: `Docs/researches/groups/group-007431-7b2bcbae26f1_research.md`

## `sources/mold/third-party/zlib/old/os2/zlib.def`
Purpose: OS/2 module-definition file listing exported zlib symbols for a shared library build. Important content is the `LIBRARY Z`, code/data segment attributes, and the explicit `EXPORTS` list covering core compression, gzip APIs, and utilities like `zError` and `get_crc_table`. Integration role is ABI/export control for legacy OS/2 builds; risk is obvious export-list staleness versus newer zlib APIs.
