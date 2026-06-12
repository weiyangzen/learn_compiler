# Research: sources/rust-clippy/clippy_lints/src/methods/unwrap_expect_used.rs

## Purpose
Implements lints for `unwrap`, `expect`, `unwrap_err`, and `expect_err` usage.

## Important APIs/Data Structures
The module defines `Variant` for the unwrap/expect family and exposes `pub(super) fn check` plus `pub(super) fn check_call`. The variant supplies lint identity and message details.

## Control Flow
The method-call check classifies the method name and receiver type, then emits the configured lint unless the context is excluded. `check_call` handles function-call forms of unwrap/expect-like APIs when applicable.

## Dependencies
Uses HIR method and call inspection, type resolution, diagnostic builders, and source context for notes or suggestions.

## Integration Points
Emits the parent unwrap/expect lint constants. It is called from the central methods lint and possibly call-expression analysis for function forms.

## Risks
These lints are policy-oriented and can be noisy in tests or prototypes. Correct configuration and allow/deny levels matter more than suggestion precision.

## Test/Build Signals
Tests should include all unwrap/expect variants, `Option` and `Result`, allowed contexts, function-call forms, and lint-level configuration behavior.
