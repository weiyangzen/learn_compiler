# Research: sources/rust/tests/ui/consts/const-fn-zst-args.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const fn zst args`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful build/codegen.

## Important APIs/Data Structures
- `struct Zst` is declared in `struct Zst {}`.
- `fn foo` is declared in `const fn foo(val: Zst) -> Zst { val }`.
- `const FOO` is declared in `const FOO: Zst = foo(Zst {});`.
- `fn main` is declared in `fn main() {`.
- `const _` is declared in `const _: Zst = FOO;`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 2 named const item(s).

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ build-pass`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
