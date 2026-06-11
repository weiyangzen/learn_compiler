# Research: sources/llvm-project/llvm/tools/llvm-diff/lib/DiffConsumer.cpp

Source group: `group-007200-7776ac961884`
Grouped report: `Docs/researches/groups/group-007200-7776ac961884_research.md`

## `sources/llvm-project/llvm/tools/llvm-diff/lib/DiffConsumer.cpp`
Implements the concrete reporting consumer for IR diffs. Key pieces are `ComputeNumbering` for anonymous SSA numbering, context-sensitive `printValue`, `header` generation that reports nested function/block/instruction context once, and `log`/`logf`/`logd` output methods including colored left/right instruction diff output. Dependencies include IR instruction classes, `WithColor`, and the `DiffLog` interfaces; integration role is user-facing formatting for `DifferenceEngine` events. Risks/study notes: `logd` prints matching instructions to `dbgs()` rather than the main output stream, which is surprising and may be intentional debug behavior or a latent output bug.
