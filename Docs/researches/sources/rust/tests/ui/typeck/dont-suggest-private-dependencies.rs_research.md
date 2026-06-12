# Research: sources/rust/tests/ui/typeck/dont-suggest-private-dependencies.rs

## Purpose
This Rust UI test covers type checking diagnostics and recovery. The local stress points are associated types, diagnostic suggestions. It is tied to regression issue(s) #138191, #142676. Top-level comments frame the case as: `Don't suggest importing a function from a private dependency.`; `Issues: #138191, #142676`; `Avoid suggesting traits from std-private deps`.

## Important APIs/Data Structures
- Important declarations include `trait DecoyRead` at line 15; `fn read1` at line 16; `impl` at line 18; `struct VecReader` at line 20; `impl std` at line 22; `fn read` at line 23; `fn main` at line 32.

## Control Flow
The test is driven from `main`, which constructs the key expressions that force type checking, inference, or diagnostic emission. Inline diagnostic annotations mark the exact statements or items expected to fail, keeping the control-flow focus on compiler behavior rather than runtime execution.

## Dependencies
imports `public_dep::B`; extern crates `public_dep`; UI-test directives `@ forbid-output: compiler_builtins`, `@ forbid-output: object`, `@ aux-crate:public_dep=public-dep.rs`, `@ compile-flags: -Zunstable-options`, `@ forbid-output: private_dep`.

## Integration Points
- Integrated directly into Rust compiletest as a standalone UI test file.
- Compiletest directives in the source select revisions, editions, flags, pass/fail mode, or environment setup.
- Inline annotations connect source spans to expected diagnostics, so `.stderr` output and compiler wording are likely coupled to this file.

## Risks
- Lifetime wording or region-inference behavior can shift diagnostics without changing the minimal source.
- Expected-error annotations make this test fragile to diagnostic span, label, and suggestion changes.

## Test/Build Signals
- Directives: `@ forbid-output: compiler_builtins`; `@ forbid-output: object`; `@ aux-crate:public_dep=public-dep.rs`; `@ compile-flags: -Zunstable-options`; `@ forbid-output: private_dep`.
- Inline diagnostic signal: error=3.
- Representative annotations: error at line 25 (`no method named `read` found for struct `Vec<u8>``); error at line 34 (`no associated function or constant named `cast_from_lossy` found for type `u8``); error at line 36 (`no associated function or constant named `foo` found for struct `B``).
- The expected outcome is compile failure with diagnostics matching the annotations and generated stderr.
