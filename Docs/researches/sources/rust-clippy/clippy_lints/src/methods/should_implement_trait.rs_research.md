# Research: sources/rust-clippy/clippy_lints/src/methods/should_implement_trait.rs

## Purpose
Warns when inherent methods have names and signatures resembling standard trait methods, suggesting implementing the trait instead.

## Important APIs/Data Structures
The entry point is `pub(super) fn check_impl_item`. `ShouldImplTraitCase` describes method names, expected argument counts, and output requirements. `TRAIT_METHODS` is the table of known trait-method cases, and `OutType` models return-type constraints.

## Control Flow
For each implementation item, the check compares the method name and signature against the static trait-method table. Matching cases emit a help diagnostic pointing to the corresponding trait implementation.

## Dependencies
Uses HIR impl item data, diagnostic helpers, symbols, and type/signature information.

## Integration Points
Although located under methods, this check integrates with impl-item linting and emits `SHOULD_IMPLEMENT_TRAIT`.

## Risks
The table-driven approach can produce false positives for intentionally trait-like APIs. Signature matching must be precise enough to avoid unrelated same-name methods.

## Test/Build Signals
Tests should cover each table family, mismatched arity/output types, inherent methods that already implement traits, and naming edge cases.
