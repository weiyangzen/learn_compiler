# Research: sources/llvm-project/llvm/tools/llvm-profgen/ErrorHandling.h

Source group: `group-007211-a499e8d7df24`
Grouped report: `Docs/researches/groups/group-007211-a499e8d7df24_research.md`

## `sources/llvm-project/llvm/tools/llvm-profgen/ErrorHandling.h`
Purpose: shared fatal-error/warning helpers for `llvm-profgen`.

Important symbols/configuration:
- `exitWithError` overloads for `Twine`, `std::error_code`, and `Error`.
- `unwrapOrError(Expected<T>)` for fail-fast extraction.
- `emitWarningSummary` prints a percentage/count summary line.

Dependencies:
- Uses LLVM `WithColor`, `Error`, `Errc`, and `Twine`.

Integration role:
- Centralizes tool-branded error printing (`llvm-profgen`) and consistent fatal-exit behavior across readers/generators.

Risks:
- `exitWithError(Error E, StringRef Whence)` converts through `errorToErrorCode`, which may flatten richer structured errors.
- Helpers are inline and fatal; callers cannot recover.

Study notes:
- `emitWarningSummary` is used heavily in perf parsing/unwinding quality reporting.
