# Research: sources/rust/tests/ui/pattern/usefulness/doc-hidden-fields.rs

## Purpose
This UI pattern test targets the pattern behavior named `doc-hidden-fields.rs` and keeps rustc diagnostics and accept/reject behavior stable. In the broader `pattern` UI-test area, it covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: struct `InCrate`, fn `main`.
- Important tested constructs: foreign/unsafe syntax, usefulness/exhaustiveness analysis.
- Struct or tuple-struct definitions supply fields and constructors for destructuring and pattern-shape validation.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: struct `InCrate`, fn `main`.
- Focused constructs in the file include foreign/unsafe syntax, usefulness/exhaustiveness analysis.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Auxiliary crate dependencies declared by the test: `hidden.rs`.
- The source imports an external or auxiliary crate with `extern crate`, so name resolution crosses crate boundaries.
- Crate or item attributes observed include: `doc(hidden)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.
- The `aux-build` directive links this source to a companion auxiliary crate during the UI-test build.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.
- Cross-crate setup must keep auxiliary crate names and exported items synchronized with this test source.
- Usefulness tests are sensitive to changes in constructor enumeration, hidden fields, non-exhaustive handling, and inhabitedness reasoning.

## Test/Build Signals
- Visible UI directives: //@ aux-build:hidden.rs.
- Inline diagnostic annotations present: ERROR=4.
- Representative annotated diagnostics: ERROR `pattern requires `..` due to inaccessible fields`; ERROR `pattern does not mention field `two` and inaccessible fields`; ERROR `pattern does not mention field `two``.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
