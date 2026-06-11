# Research: sources/llvm-project/llvm/tools/llvm-diff/llvm-diff.cpp

Source group: `group-007200-7776ac961884`
Grouped report: `Docs/researches/groups/group-007200-7776ac961884_research.md`

## `sources/llvm-project/llvm/tools/llvm-diff/llvm-diff.cpp`
CLI driver for the diff engine. It parses two required IR filenames plus optional global names, reads modules via `parseIRFile`, and either diffs named functions or whole modules using `DiffConsumer` and `DifferenceEngine`, returning whether differences were found. Dependencies are `IRReader`, `LLVMContext`, `WithColor` categories, and the internal diff library; integration role is the user-facing `llvm-diff` executable. Risk/study notes: only functions are addressable through `GlobalsToCompare` despite the name, and parse errors print through `SMDiagnostic`.
