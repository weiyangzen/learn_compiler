# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/ValidationEvent.h

Source group: `group-007203-28c94fbe98dd`
Grouped report: `Docs/researches/groups/group-007203-28c94fbe98dd_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/ValidationEvent.h`
- Purpose: declares the validation-event enum and CLI option adapter.
- Important symbols: `enum ValidationEvent`, lookup helpers, and `ValidationEventOptions::apply()` which injects literal options into LLVM command-line parsers.
- Dependencies: LLVM `StringRef` and `Error`.
- Integration role: used by `llvm-exegesis.cpp` to define `--validation-counter`.
- Study notes: mapping from enum to actual perf events is not here; comments point to target TableGen/TableDef data.
