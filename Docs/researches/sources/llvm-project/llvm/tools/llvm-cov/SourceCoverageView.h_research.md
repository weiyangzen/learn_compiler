# Research: sources/llvm-project/llvm/tools/llvm-cov/SourceCoverageView.h

Source group: `group-007199-0f29a9105884`
Grouped report: `Docs/researches/groups/group-007199-0f29a9105884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cov/SourceCoverageView.h`
- Purpose: declarations for source coverage views, subview records, and format-aware output file creation.
- Important symbols/configuration: `ExpansionView`, `InstantiationView`, `BranchView`, `MCDCView`; abstract `CoveragePrinter`; abstract `SourceCoverageView` rendering interface plus storage for coverage data and nested subviews.
- Dependencies: includes view options, summary info, coverage mapping, and memory buffers.
- Integration role: defines the common model used by text and HTML renderers and by `CodeCoverageTool` when constructing file/function views.
- Risks and study notes: rendering is split into many protected virtual hooks, so subclass behavior is distributed rather than centralized; `BinaryCounters` is derived at construction time from options or coverage encoding, which affects all later numeric formatting.
