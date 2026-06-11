# Research: sources/mold/third-party/xxhash/tests/bench/main.c

Source group: `group-007424-943edd4cd285`
Grouped report: `Docs/researches/groups/group-007424-943edd4cd285_research.md`

## `sources/mold/third-party/xxhash/tests/bench/main.c`
Purpose: CLI frontend for the benchmark tool. Important symbols: integer parser `readIntFromChar()`, command matching helpers, defaults for size ranges, `hashID()` lookup, and `main()` dispatch that selects subset of hashes and size ranges before running all sweep types. Dependencies: `bhDisplay.h` and `hashes.h`. Integration role: user-facing executable for reproducible CSV output over the benchmark library. Risks/study notes: numeric parsing relies on asserts for overflow; `isCommand()`/`longCommandWArg()` accept prefix matches rather than exact full-string equality.
