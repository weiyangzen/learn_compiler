# Research: sources/llvm-project/llvm/tools/llvm-cov/SourceCoverageViewText.h

Source group: `group-007200-7776ac961884`
Grouped report: `Docs/researches/groups/group-007200-7776ac961884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cov/SourceCoverageViewText.h`
Declares the text-mode equivalents of the HTML coverage printer/view classes. Important symbols are `CoveragePrinterText`, `CoveragePrinterTextDirectory`, and `SourceCoverageViewText`, each overriding the same abstract hooks as the HTML backend for creation and rendering. It depends only on `SourceCoverageView.h` and coverage types; integration-wise it exposes the text backend selected elsewhere in llvm-cov. Study note: comments explicitly say the directory implementation parallels HTML, which is a useful cue when comparing behaviors.
