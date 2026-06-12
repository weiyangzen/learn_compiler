# Research: sources/rust/src/tools/clippy/clippy_lints_internal/src/produce_ice.rs

## Purpose
This is a deliberately artificial internal lint used to test Clippy's customized internal compiler error path by producing a delayed bug for a specially named function.

## Important APIs/Data Structures
The pass is `ProduceIce`, declared for the `PRODUCE_ICE` lint. The helper `is_trigger_fn` identifies a normal function named `it_looks_like_you_are_trying_to_kill_clippy`.

## Control Flow
As an `EarlyLintPass`, `check_fn` runs during AST linting. It calls `is_trigger_fn`, and for the trigger name it emits `span_delayed_bug` with the message `Would you like some help with that?`. Closures are explicitly ignored.

## Dependencies
The file depends only on rustc AST visit function kinds, early lint context/session access, `NodeId`, and `Span`.

## Integration Points
Registered in `lib.rs` as an early pass. Its role is test infrastructure rather than a production style check; the declared lint's normal warning message is not expected to appear because execution enters the delayed-bug path.

## Risks
The trigger name is intentionally magic. Accidental use in tests or internal examples can force ICE behavior. Because it is early-phase, it does not rely on type checking or HIR.

## Test/Build Signals
The primary signal is a compiletest case that expects Clippy's ICE output. Ordinary lint UI tests should not use the trigger function name.
