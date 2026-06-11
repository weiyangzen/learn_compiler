# Research: sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/sample.json

Source group: `group-007187-359102f36f2d`
Grouped report: `Docs/researches/groups/group-007187-359102f36f2d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-original-di-preservation/Inputs/sample.json`
Single JSON bug payload for the non-origin reporting path. The important symbols are repeated `DILocation` bug entries for functions `fn`/`fn1` under pass `no-name`; it drives report generation and summary counting. Risk is mainly around duplicate bug handling and preserving row order/counts when converting to HTML.
