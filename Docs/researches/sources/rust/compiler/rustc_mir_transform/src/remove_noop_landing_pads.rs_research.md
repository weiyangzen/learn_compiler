# Research: sources/rust/compiler/rustc_mir_transform/src/remove_noop_landing_pads.rs

## Purpose
This required unwind-strategy pass removes no-op landing pads and replaces unwind edges to them with `UnwindAction::Continue`, improving generated code for unwinding targets.

## Important APIs/Data Structures
The pass is `RemoveNoopLandingPads`. It uses `DenseBitSet<BasicBlock>` to track identified no-op landing pads and `MirPatch` to ensure an empty resume block exists.

## Control Flow
`run_pass` exits unless the panic strategy unwinds and the body contains an `UnwindResume`. It traverses blocks in postorder, marking blocks as no-op landing pads if their statements are inert in cleanup context and all relevant successors are already no-op pads. If any exist, it creates or reuses a resume block, changes unwind actions targeting no-op pads to `Continue`, and retargets normal successors that jump through no-op pads to the resume block.

## Dependencies
The file depends on MIR traversal, `TerminatorKind`, `UnwindAction`, `StatementKind`, `DenseBitSet`, `MirPatch`, and tracing instrumentation.

## Integration Points
Shim generation and normal runtime pipelines run this before codegen-sensitive cleanup. LLVM quality is the stated motivation.

## Risks
Classifying a landing pad as no-op is subtle: assignments to locals are accepted as inert, but other assignments, intrinsics, calls, drops, asserts, and terminates are not. Cleanup and non-cleanup semantics must not be confused.

## Test/Build Signals
Signals are unwind MIR tests, LLVM/codegen quality checks for panic paths, MIR validation, and runtime tests with cleanup code that must still execute.
