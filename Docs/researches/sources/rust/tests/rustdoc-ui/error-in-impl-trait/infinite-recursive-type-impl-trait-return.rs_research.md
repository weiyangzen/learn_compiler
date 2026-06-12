# Research: sources/rust/tests/rustdoc-ui/error-in-impl-trait/infinite-recursive-type-impl-trait-return.rs

## Purpose
This source is a rustdoc recovery around impl Trait diagnostics test focused on infinite recursive type impl trait return. Edition selection is explicit, so parser or lint behavior is expected to be edition-sensitive. Expected annotations cover ERROR diagnostics rather than normal successful documentation only.
Key local themes: `rustdoc`, `async`.

## Important APIs and Data Structures
Primary declared Rust items are `fn f`, `enum E`, `fn main`.
Attributes shape the test surface: `#[derive(Debug)`.
Representative first code token: `pub async fn f() -> impl std::fmt::Debug {`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn f`, `enum E`, `fn main`) create the namespace, type, or diagnostic context under test. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are type checking, opaque type lowering, diagnostic recovery, and rustdoc item collection.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change. Edition-specific parser behavior can change the expected AST or warning set.

## Test and Build Signals
Compiletest/rustdoc directives include `normalize-stderr: "\`.*\`" -> "\`DEF_ID\`"`, `normalize-stdout: "\`.*\`" -> "\`DEF_ID\`"`, `edition:2018`. Expected diagnostic markers: ERROR=1. Crate/item attributes observed include `#[derive(Debug)`. The file has 14 lines, giving a compact UI-test surface for golden-output review.
