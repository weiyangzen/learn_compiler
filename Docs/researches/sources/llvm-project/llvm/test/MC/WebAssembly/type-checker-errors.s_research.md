# Research: sources/llvm-project/llvm/test/MC/WebAssembly/type-checker-errors.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/type-checker-errors.s`
Purpose: comprehensive negative suite for the WebAssembly assembly type checker under `+exception-handling,+reference-types,+tail-call`. Important coverage spans locals, globals, tables, blocks/loops/ifs/try-catch/try_table, direct and indirect calls, ref ops, branches, multi-value signatures, typed select, and propagation of `any` after earlier errors; integration role is locking both diagnostic content and source locations. Risk: this is the most brittle file in the group because almost every message, stack-shape printout, and line number is asserted. Study note: treat it as the behavioral spec for LLVM MC’s Wasm type checker.
