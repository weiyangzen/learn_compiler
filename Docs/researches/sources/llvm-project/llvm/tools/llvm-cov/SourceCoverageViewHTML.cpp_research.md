# Research: sources/llvm-project/llvm/tools/llvm-cov/SourceCoverageViewHTML.cpp

Source group: `group-007200-7776ac961884`
Grouped report: `Docs/researches/groups/group-007200-7776ac961884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cov/SourceCoverageViewHTML.cpp`
Implements llvm-cov’s HTML renderer: file/index creation, inline CSS/JS emission, directory index generation, and per-line/per-subview rendering. Key helpers are `escape` (tab expansion + HTML escaping), `tag`/`a` HTML builders, `emitPrelude`/`emitEpilog`, summary-table emitters, and `CoveragePrinterHTMLDirectory::Reporter` for hierarchical indexes. It depends on `CoverageViewOptions`, `CoverageReport`, `DirectoryCoverageReport`, `SourceCoverageView`, and coverage model types like `LineCoverageStats`, `BranchView`, `MCDCView`; integration-wise this is the concrete HTML backend behind `show`-style source annotation. Risks/study notes: substantial string-concatenated HTML/JS means correctness depends on consistent escaping; path-link generation is separator-sensitive; navigation JS uses modern selectors like `:has`, so portability is browser-dependent; branch percentage math explicitly notes `double` precision limits for huge counts.
