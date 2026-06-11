# Research: sources/llvm-project/llvm/tools/llvm-ifs/ErrorCollector.cpp

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-ifs/ErrorCollector.cpp`
- Purpose: implements aggregated error collection with optional fatal-on-destruction semantics.
- Important symbols: `escalateToFatal()`, `addError()`, `makeError()` using `joinErrors`, `log()`, destructor behavior, and `fatalUnhandledError()`.
- Dependencies: LLVM `Error`, `WithColor`, and raw streams.
- Integration role: utility for workflows that want to try multiple operations, accumulate failures, and decide later whether to report or crash.
- Risks: `Tags` and `Errors` must stay index-aligned manually; destructor can abort the process if callers forget to drain errors after escalation.
- Study notes: unlike plain `llvm::Error`, the class intentionally allows non-fatal destruction when configured that way, consuming stored errors automatically.
