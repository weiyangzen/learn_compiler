# Research: sources/rust-clippy/clippy_lints/src/methods/wrong_self_convention.rs

## Purpose
Warns when method receiver style does not match common Rust naming conventions such as `as_*`, `into_*`, `to_*`, `from_*`, and predicate names.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. `CONVENTIONS` maps naming conventions to acceptable `SelfKind` receiver styles. `Convention` implements matching and display for method-name families.

## Control Flow
The check classifies a method name against convention prefixes and then compares its receiver kind. If the receiver violates the expected convention and the method is not excluded by context, it emits help explaining the expected receiver form.

## Dependencies
Uses HIR method metadata, receiver classification from the parent lint infrastructure, naming symbols/strings, and `span_lint_and_help`.

## Integration Points
Emits `WRONG_SELF_CONVENTION`. It is invoked while visiting method definitions rather than ordinary call expressions.

## Risks
Naming conventions are heuristic. Some APIs intentionally deviate for domain reasons, so the lint should provide guidance rather than mechanical rewrites.

## Test/Build Signals
Tests should include each convention family, allowed receiver kinds, methods without receivers, trait impl contexts, and intentional exceptions.
