# Research: sources/rust/tests/ui/return/infer-return-ty-for-fn-sig-issue-125488.rs

## Purpose
This negative UI test covers return expression diagnostics for `infer return ty for fn sig issue 125488`. It isolates where `return` is legal, how return type inference is reported, and which suggestions should or should not cross item boundaries.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `main`, struct `S`, fn `f1`, fn `f2`, fn `f3`, fn `f4`. Main semantic features: lifetime/region parameters, associated types/projections, array repeat expressions, return expression behavior. The source is small and purpose-built: 33 physical lines, 27 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 4 inline diagnostic marker lines. Representative code fragments: `#[allow(dead_code)]`; `fn main() {`; `struct S<'a>(&'a ());`; `fn f1(s: S<'_>) -> _ {`; `s`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. Explicit `return` expressions are part of the diagnostic surface. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/return` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/return/infer-return-ty-for-fn-sig-issue-125488.rs`.

## Risks
Risk is in expression classification around item boundaries and return type inference; diagnostics must not suggest fixes that cross const, enum, or function contexts incorrectly. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ run-rustfix; #[allow(dead_code)]. Expected diagnostics include: `ERROR the placeholder _ is not allowed`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
