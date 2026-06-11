# Research: sources/llvm-project/llvm/unittests/SandboxIR/TrackerTest.cpp

Source group: `group-007256-71b859ae3bee`
Grouped report: `Docs/researches/groups/group-007256-71b859ae3bee_research.md`

## `sources/llvm-project/llvm/unittests/SandboxIR/TrackerTest.cpp`
- Purpose: regression suite for `sandboxir::Context` / tracker checkpoint semantics across IR mutation APIs: operand rewrites, instruction motion, insertion/removal, flag/metadata-like setters, EH terminators, globals, and debug-only snapshot checking.
- Important symbols: `TrackerTest` fixture with `parseIR()` and `getBasicBlockByName()`; repeated `Ctx.save()`, `Ctx.revert()`, `Ctx.accept()` usage; helper `checkCmpInst()`; debug-only `sandboxir::IRSnapshotChecker`.
- Dependencies: LLVM IR parser and core IR classes, `llvm/SandboxIR/*` wrappers, `gtest`, `gmock` matchers, and raw LLVM IR strings used as minimal programs.
- Integration role: validates that SandboxIR wrapper mutators stay reversible through the tracker, including control-flow objects (`CondBrInst`, `InvokeInst`, `SwitchInst`, funclet pads), memory/atomic instructions, globals/aliases/ifuncs, and instruction list editing.
- Risks: coverage is broad but highly example-driven; several `TODO` comments note missing multi-instruction pattern tests; many assertions only check local state after revert, not deeper invariants like use-lists across more complex CFGs.
- Study notes: this file is the best catalog of mutable SandboxIR APIs and expected transactional behavior; note nested checkpoint tests under `#ifndef NDEBUG`, and that some tests call `Tracker.save()` directly while others use `Ctx.save()`.
