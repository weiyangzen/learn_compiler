# Research: sources/llvm-project/llvm/tools/llvm-ifs/ErrorCollector.h

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-ifs/ErrorCollector.h`
- Purpose: declares the `ErrorCollector` helper and documents its ownership/fatality semantics.
- Important symbols: constructor flag `UseFatalErrors`, `makeError()`, `addError()`, `escalateToFatal()`, and private logging/fatal helpers.
- Dependencies: LLVM `Error` and raw streams.
- Integration role: reusable support code for `llvm-ifs`.
- Study notes: copy is disabled; move is intentionally omitted pending a tested use case.
