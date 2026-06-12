# Research: sources/rust/tests/ui/pattern/complexity_limit.rs

## Purpose
This UI pattern test targets the pattern behavior named `complexity_limit.rs` and keeps rustc diagnostics and accept/reject behavior stable. In the broader `pattern` UI-test area, it covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: struct `BaseCommand`, fn `request_key`, fn `main`.
- Important tested constructs: slice/rest patterns.
- Feature-gated surface area: `rustc_attrs`.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: struct `BaseCommand`, fn `request_key`, fn `main`.
- Focused constructs in the file include slice/rest patterns.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `rustc_attrs`.
- Crate or item attributes observed include: `pattern_complexity_limit = "10000"`, `derive(Default)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=1.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
