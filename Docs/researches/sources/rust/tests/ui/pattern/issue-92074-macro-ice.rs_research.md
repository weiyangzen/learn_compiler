# Research: sources/rust/tests/ui/pattern/issue-92074-macro-ice.rs

## Purpose
This UI pattern test targets the pattern behavior named `issue-92074-macro-ice.rs` and keeps rustc diagnostics and accept/reject behavior stable. In the broader `pattern` UI-test area, it covers pattern parsing, type checking, borrow checking, match ergonomics, and usefulness/exhaustiveness behavior.

## Important APIs/Data Structures
- Named Rust items in this source: enum `En`, fn `get_usize`, macro_rules! `force_expr`, macro_rules! `force_pat`, macro_rules! `make_vec`, macro_rules! `make_pat`, fn `f`, impl `core`, static `str`, fn `main`.
- Important tested constructs: slice/rest patterns, range patterns, macro expansion interaction.
- Enums or variants provide constructors used by pattern matching, exhaustiveness, and constructor/field-count diagnostics.

## Control Flow
- Test items construct pattern positions in lets, matches, parameters, and loops; rustc then parses, resolves, type-checks, borrow-checks, and reports annotated diagnostics.
- `main` is the central execution or compilation context and sequences the expressions, lets, matches, or calls under test.
- `let` statements place the tested syntax directly in pattern or initializer positions, often before later control flow is relevant.
- Macro invocations or definitions add an expansion boundary where parser and diagnostic behavior must remain stable.
- Local declarations provide the minimal types, traits, constants, or functions needed to reach the targeted compiler phase: enum `En`, fn `get_usize`, macro_rules! `force_expr`, macro_rules! `force_pat`, macro_rules! `make_vec`, macro_rules! `make_pat`.
- Focused constructs in the file include slice/rest patterns, range patterns, macro expansion interaction.

## Dependencies
- Rust compiler UI-test harness directives (`//@ ...`) drive compilation mode, revisions, editions, flags, and auxiliary crates.
- Crate or item attributes observed include: `allow(unreachable_code)`.

## Integration Points
- Integrates with rustc pattern parsing, HIR lowering, type inference, borrow checking, match ergonomics, and usefulness/exhaustiveness diagnostics.

## Risks
- Pattern grammar, default binding modes, usefulness analysis, const-pattern semantics, or borrow checking changes can affect these expectations.
- Inline diagnostics are span- and wording-sensitive; even improved recovery can require blessed output updates.

## Test/Build Signals
- No top-level `//@` directive is visible, so the file relies on default compile-fail UI-test behavior unless inline annotations indicate otherwise.
- Inline diagnostic annotations present: ERROR=3.
- Representative annotated diagnostics: ERROR `arbitrary expressions aren't allowed`; ERROR `arbitrary expressions aren't allowed`; ERROR `arbitrary expressions aren't allowed`.
- The expected signal is a stable compile-fail diagnostic stream matching the inline annotations and generated stderr snapshot.
