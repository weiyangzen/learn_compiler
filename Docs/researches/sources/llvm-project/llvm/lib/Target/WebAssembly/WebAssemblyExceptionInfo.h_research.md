# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyExceptionInfo.h

Source group: `group-006604-e5c6a7b9916c`
Grouped report: `Docs/researches/groups/group-006604-e5c6a7b9916c_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyExceptionInfo.h`
- Purpose: declares the exception-region data model (`WebAssemblyException`) and the `WebAssemblyExceptionInfo` machine-function analysis pass.
- Important symbols/configuration: `WebAssemblyException` stores `EHPad`, `ParentException`, nested `SubExceptions`, ordered `Blocks`, and fast-membership `BlockSet`. `WebAssemblyExceptionInfo` maps each BB to its innermost exception via `BBMap` and owns `TopLevelExceptions`.
- Dependencies: uses wasm target headers, `SmallPtrSet`, and machine-function pass infrastructure.
- Integration role: provides a structured exception tree for passes that need nesting/containment queries, especially CFG sorting and stackification.
- API highlights: exception objects expose containment checks for both exceptions and BBs, ordered block traversal, subexception traversal, and depth computation. The analysis exposes `getExceptionFor`, `changeExceptionFor`, `recalculate`, and printing.
- Risks: comments make the semantic model explicit: only the catch part is modeled at this stage, not `try`/`end` markers. Any consumer must not assume begin/end machine instructions already exist.
- Study notes: the header comments are important because they define the abstraction boundary used by later passes: “catch region” structure is computed before structured wasm instructions are inserted.
