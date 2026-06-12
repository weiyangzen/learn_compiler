# Research: sources/rust/tests/ui/pattern/usefulness/auxiliary/unstable.rs

## Purpose
This UI pattern test targets the pattern behavior named `unstable.rs` and keeps rustc diagnostics and accept/reject behavior stable. In the broader `pattern` UI-test area, it covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: enum `UnstableEnum`, struct `UnstableStruct`.
- Important tested constructs: cross-crate auxiliary integration, usefulness/exhaustiveness analysis.
- Feature-gated surface area: `staged_api`.
- Enums or variants provide constructors used by pattern matching, exhaustiveness, and constructor/field-count diagnostics.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: enum `UnstableEnum`, struct `UnstableStruct`.
- Focused constructs in the file include cross-crate auxiliary integration, usefulness/exhaustiveness analysis.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `staged_api`.
- This file is itself an auxiliary source and is intended to be compiled for another UI test rather than as a standalone scenario.
- Crate or item attributes observed include: `stable(feature = "stable_test_feature", since = "1.0.0")`, `unstable(feature = "unstable_test_feature", issue = "none")`, `derive(Default)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.
- Usefulness tests are sensitive to changes in constructor enumeration, hidden fields, non-exhaustive handling, and inhabitedness reasoning.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- No inline `//~` diagnostics are visible; pass/fail intent comes from directives or compile outcome.
- The expected signal is determined by the UI harness defaults and any generated stderr snapshot for this source.
