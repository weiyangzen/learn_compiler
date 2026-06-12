# Research: sources/rust/tests/rustdoc-ui/error-in-impl-trait/infinite-recursive-type-2.rs

## Purpose
This source is a rustdoc recovery around impl Trait diagnostics test focused on infinite recursive type 2.
Key local themes: `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `fn f`, `enum E`.
Representative first code token: `pub fn f() -> impl Sized {`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`fn f`, `enum E`) create the namespace, type, or diagnostic context under test. With no explicit annotations, the meaningful control flow is compilation/documentation traversal itself.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are type checking, opaque type lowering, diagnostic recovery, and rustdoc item collection.

## Risks
The main risk is accidental broadening or weakening of the regression so it no longer covers the intended rustdoc path.

## Test and Build Signals
No explicit compiletest directives are present; this file relies on the default harness behavior for its directory. No inline `//~` diagnostic expectations were found in the source. The file has 8 lines, giving a compact UI-test surface for golden-output review.
