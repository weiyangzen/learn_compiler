# Research: sources/llvm-project/llvm/tools/llvm-cov/SourceCoverageView.cpp

Source group: `group-007199-0f29a9105884`
Grouped report: `Docs/researches/groups/group-007199-0f29a9105884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cov/SourceCoverageView.cpp`
- Purpose: core implementation for building and printing hierarchical source-level coverage views.
- Important symbols/configuration: `CoveragePrinter` output-path logic, `CoveragePrinter::create()` factory, `SourceCoverageView::create()` factory, `formatCount()` engineering notation, `shouldRenderRegionMarkers()`, and `print()` traversal over source lines and subviews.
- Dependencies: depends on HTML/text renderer subclasses, filesystem/path utilities, line iteration, and coverage data iterators.
- Integration role: normalizes file/output paths, chooses the concrete renderer by format, stores expansions/branches/instantiations/MC/DC subviews, and prints the main annotated source with nested subviews in stable sorted order.
- Risks and study notes: `print()` mixes source-file iteration with coverage iterators and subview iterators, so off-by-one issues here affect all renderers; `BinaryCounters` switches counts to 0/1 either by option or when coverage data is single-byte encoded.
