# Research: sources/llvm-project/llvm/tools/llvm-diff/lib/DiffConsumer.h

Source group: `group-007200-7776ac961884`
Grouped report: `Docs/researches/groups/group-007200-7776ac961884_research.md`

## `sources/llvm-project/llvm/tools/llvm-diff/lib/DiffConsumer.h`
Declares the abstract `Consumer` interface and the default `DiffConsumer` implementation. Important symbols are the context-enter/exit and three log methods, plus `DiffContext` state for numbering and nested-difference tracking. Dependencies are `DiffLog`, LLVM ADTs, IR `Value`, and output streams; integration role is the callback boundary between the diff engine and presentation. Study note: `Consumer`/`Oracle` both use `anchor()` idioms to force vtable emission.
