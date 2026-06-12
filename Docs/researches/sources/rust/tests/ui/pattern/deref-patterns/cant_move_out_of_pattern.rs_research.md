# Research: sources/rust/tests/ui/pattern/deref-patterns/cant_move_out_of_pattern.rs

## Purpose
This UI pattern test targets the pattern behavior named `cant_move_out_of_pattern.rs` and keeps rustc diagnostics and accept/reject behavior stable. In the broader `pattern` UI-test area, it covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: struct `Struct`, fn `cant_move_out_vec`, fn `cant_move_out_rc`, fn `cant_move_out_vec_implicit`, struct `Container`, fn `cant_move_out_rc_implicit`, fn `main`.
- Important tested constructs: macro expansion interaction, deref-pattern experiment.
- Feature-gated surface area: `deref_patterns`.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `match` arms force pattern construction, usefulness checking, exhaustiveness/unreachability analysis, and per-arm binding-mode validation.
- Macro invocations or definitions add an expansion boundary where parser and diagnostic behavior must remain stable.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: struct `Struct`, fn `cant_move_out_vec`, fn `cant_move_out_rc`, fn `cant_move_out_vec_implicit`, struct `Container`, fn `cant_move_out_rc_implicit`.
- Focused constructs in the file include macro expansion interaction, deref-pattern experiment.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Unstable feature gates used here: `deref_patterns`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Feature-gated syntax can change as the feature evolves, making both acceptance and diagnostics unstable.
- Borrow-checking and binding-mode tests can shift when MIR borrowck, match ergonomics, or move analysis changes.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=4.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
