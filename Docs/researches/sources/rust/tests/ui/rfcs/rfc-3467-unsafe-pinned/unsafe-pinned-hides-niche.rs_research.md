# Research: sources/rust/tests/ui/rfcs/rfc-3467-unsafe-pinned/unsafe-pinned-hides-niche.rs

## Purpose
- This Rust UI test focuses on unsafe_pinned field semantics and niche behavior. It is expected to type-check successfully, using a compact crate to pin compiler behavior for `unsafe-pinned-hides-niche.rs`.
- Source comments describe intent: this test ensures that UnsafePinned hides the niche of its inner type, just like UnsafeCell does.

## Important APIs/Data Structures
- Declared items include 1 macro, 1 const: `macro assert_size_is`, `const _`.
- Notable crate/item attributes: `#![crate_type = "lib"]`, `#![feature(unsafe_pinned)]`.

## Control Flow
- Control flow is mostly declarative: item definitions, constants, attributes, or patterns are enough for the compiler pass under test to run.
- Key execution/checking paths cover unsafe function or ABI boundaries; runtime assertions/macros: `assert!`.

## Dependencies
- Rust paths pulled into scope: `std::num::NonZero`, `std::pin::UnsafePinned`.
- Feature gates/unstable switches: `unsafe_pinned`.

## Integration Points
- Integrated through Rust's UI compiletest suite at its source path; the harness interprets `//@` directives and inline `//~` annotations directly from this file.
- Harness directives present: `check-pass`.

## Risks
- Feature-gated syntax can change parser, lowering, or type-check paths; removing or stabilizing a feature gate may require revisiting this test.

## Test/Build Signals
- Compiletest directives: `check-pass`.
- No inline `//~` diagnostics were found; success is judged by compile/run mode and assertions.
- Runtime/check assertions or macros observed: `assert!`.

## Source-Local Evidence
- Line count: 29; non-empty lines: 23.
- Item count by scan: 2; inline diagnostic count: 0; directive count: 1.
- Research scope was limited to this listed source file; no external stderr baselines or unrelated project files were consulted.
