# Research: sources/llvm-project/llvm/tools/llvm-debuginfo-analyzer/Options.h

Source group: `group-007200-7776ac961884`
Grouped report: `Docs/researches/groups/group-007200-7776ac961884_research.md`

## `sources/llvm-project/llvm/tools/llvm-debuginfo-analyzer/Options.h`
Declares the analyzer’s command-line globals and custom parser type. Important symbols are `OffsetParser`, `OffsetOptionList`, all exported option categories/lists, `ReaderOptions`, and `propagateOptions()`. Dependencies are LogicalView line/scope/symbol/type headers and `CommandLine`. Study note: this header is the bridge between generic reader code and the concrete command-line frontend.
