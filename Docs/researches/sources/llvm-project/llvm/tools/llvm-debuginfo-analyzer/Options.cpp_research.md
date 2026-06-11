# Research: sources/llvm-project/llvm/tools/llvm-debuginfo-analyzer/Options.cpp

Source group: `group-007200-7776ac961884`
Grouped report: `Docs/researches/groups/group-007200-7776ac961884_research.md`

## `sources/llvm-project/llvm/tools/llvm-debuginfo-analyzer/Options.cpp`
Houses nearly all CLI surface for the analyzer and copies parsed values into a shared `LVOptions` object. Important symbols are custom `OffsetParser`, global `ReaderOptions`, a large set of option categories/lists for attributes, compare/output/print/report/select/warning/internal modes, and `propagateOptions()` which transfers CLI values into sets and resolves dependencies. Dependencies are the LogicalView option enums/types from `llvm/DebugInfo/LogicalView`, plus LLVM `CommandLine`; integration role is central configuration plumbing for the analyzer. Risks/study notes: many options are hidden, selection behavior depends on regex/case settings, and correctness of the tool’s behavior is highly coupled to `ReaderOptions.resolveDependencies()` in code not shown here.
