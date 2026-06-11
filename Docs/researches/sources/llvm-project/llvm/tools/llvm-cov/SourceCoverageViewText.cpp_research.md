# Research: sources/llvm-project/llvm/tools/llvm-cov/SourceCoverageViewText.cpp

Source group: `group-007200-7776ac961884`
Grouped report: `Docs/researches/groups/group-007200-7776ac961884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cov/SourceCoverageViewText.cpp`
Implements the text renderer for llvm-cov, including flat and directory index generation plus ANSI-colored source annotation. Core logic mirrors the HTML backend: `CoveragePrinterText{,Directory}` manage output files and indexes, while `SourceCoverageViewText` renders prefixes, coverage/line-number columns, inline highlighting, region markers, expansion views, branch summaries, MC/DC summaries, and instantiation views. It depends on `CoverageReport`, `DirectoryCoverageReport`, `SourceCoverageView`, LLVM path/filesystem utilities, and color-capable streams; integration role is the plain-text backend for `llvm-cov show/report`. Risks/study notes: rendering relies on exact column widths and segment ordering; debug output goes to `errs()`; `equivalent` behavior with wrapped segments and expansion columns should be compared against the HTML backend when investigating discrepancies.
