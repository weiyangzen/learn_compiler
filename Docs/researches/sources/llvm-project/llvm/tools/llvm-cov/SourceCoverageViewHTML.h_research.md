# Research: sources/llvm-project/llvm/tools/llvm-cov/SourceCoverageViewHTML.h

Source group: `group-007200-7776ac961884`
Grouped report: `Docs/researches/groups/group-007200-7776ac961884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cov/SourceCoverageViewHTML.h`
Declares the HTML coverage printer stack: `CoveragePrinterHTML`, hierarchical `CoveragePrinterHTMLDirectory`, and `SourceCoverageViewHTML`. Important symbols are the overridden lifecycle/render hooks (`createViewFile`, `createIndexFile`, `renderLine`, `renderBranchView`, etc.), which define the contract with `CoveragePrinter`/`SourceCoverageView`. Dependencies are almost entirely upstream abstractions from `SourceCoverageView.h`; this header is the public shape used by llvm-cov’s HTML mode. Study note: behavior lives in the `.cpp`; this file is primarily useful for understanding which rendering phases are customizable.
