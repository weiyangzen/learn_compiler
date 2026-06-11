# Research: sources/llvm-project/llvm/unittests/IR/FunctionTest.cpp

Source group: `group-007247-b02021be6070`
Grouped report: `Docs/researches/groups/group-007247-b02021be6070_research.md`

## `sources/llvm-project/llvm/unittests/IR/FunctionTest.cpp`
Purpose: unit tests for `llvm::Function` container and attribute behaviors, including lazy arguments, section/alignment/personality metadata, basic-block insertion/splicing/erasure, numbering, and a small C API surface.

Important symbols/configuration: local `parseIR`, `getBBWithName`; `Function::hasLazyArguments`, `stealArgumentListFrom`; `setSection`; `getPointerAlignment(DataLayout)`; block list APIs `insert`, `splice`, `erase`; block numbering via `getBlockNumberEpoch`, `getMaxBlockNumber`, `renumberBlocks`; unwind table APIs `hasUWTable`, `setUWTableKind`; personality APIs including C wrappers `LLVMHasPersonalityFn`, `LLVMSetPersonalityFn`, `LLVMGetOrInsertFunction`.

Dependencies: LLVM IR `Function`, `Module`, asm parser, LLVM C Core API, `DataLayout`, gtest.

Integration role: covers both semantic APIs and intrusive-list behavior for moving `BasicBlock`s within and across functions. Also guards ABI-facing C API wrappers for personality and get-or-insert behavior.

Risks: splice/move tests are sensitive to parentage and use-def cleanup; several tests manually move CFG blocks between functions and include cleanup comments to avoid dangling uses. Block numbering semantics are intentionally monotonic until explicit renumbering, which is easy for consumers to misunderstand.

Study notes: the lazy-argument and numbering tests are the most conceptually important. The splicing tests are mainly container-contract coverage for `Function` as an ilist owner.
