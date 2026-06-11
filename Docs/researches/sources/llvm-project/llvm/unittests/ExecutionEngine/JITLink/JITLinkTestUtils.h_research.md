# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/JITLinkTestUtils.h

Source group: `group-007241-7c11835fea5d`
Grouped report: `Docs/researches/groups/group-007241-7c11835fea5d_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/JITLink/JITLinkTestUtils.h`
- **Purpose:** Declares mock memory-manager/context types and helper utilities for JITLink tests.
- **Important symbols/configuration:** `MockJITLinkMemoryManager` exposes overridable `Allocate/Deallocate/Abandon/Finalize` lambdas around a simple allocation object; `MockInFlightAlloc` forwards callbacks; `MockJITLinkContext` exposes overridable lookup, resolved/finalized notifications, mark-live pass, and pass-config hooks; `JoinErrorsInto` accumulates multiple `Error`s.
- **Dependencies:** `JITLink.h`, ORC executor-address abstractions, `unique_function`, and async continuation types.
- **Integration role:** Gives tests precise control over JITLink orchestration without needing real allocators or symbol resolvers.
- **Risks:** `MockJITLinkContext` destructor deallocates stored finalized allocs and reports failures, so callback sequencing matters. Many members are mutable hooks; misuse can mask real lifecycle assumptions.
- **Study notes:** This header is the main test seam for injecting failures into JITLink’s async pipeline.
