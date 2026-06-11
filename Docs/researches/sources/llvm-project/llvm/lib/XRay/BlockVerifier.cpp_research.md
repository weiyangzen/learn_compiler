# Research: sources/llvm-project/llvm/lib/XRay/BlockVerifier.cpp

Source group: `group-006705-82aea94b77ae`
Grouped report: `Docs/researches/groups/group-006705-82aea94b77ae_research.md`

## `sources/llvm-project/llvm/lib/XRay/BlockVerifier.cpp`
- Purpose: validates legal state transitions inside one FDR block.
- Key symbols/config: `State`, `TransitionTable`, `transition()`, `verify()`, plus helpers `mask`, `number`, and `recordToString`.
- Dependencies/integration: used after block indexing in `Trace.cpp`; relies on LLVM `Error`/`createStringError`.
- Risks/study notes: behavior is fully table-driven, so new record kinds require table and terminal-state updates; `EndOfBuffer` is treated specially by ignoring non-`NewBuffer` followers.
