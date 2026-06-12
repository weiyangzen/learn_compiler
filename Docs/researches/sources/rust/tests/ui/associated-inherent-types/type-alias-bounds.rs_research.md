# Research: sources/rust/tests/ui/associated-inherent-types/type-alias-bounds.rs
## Purpose
This file is a inherent associated types UI test named `type alias bounds`. It exercises successful compilation/execution, diagnostic output using a compact Rust test case rather than production library code.
Source comments/directives give additional context: `FIXME(inherent_associated_types):`; `While we currently do take some clauses of the ParamEnv into consideration`; `when performing IAT selection, we do not perform full well-formedness checking`; `for (eager) type alias definition and usage sites.`.

## Important APIs/Data Structures
- Traits: `Bound`.
- ADTs: `Source`.
- Implementations/projections: `impl Source<T>`.
- Associated/type aliases: `alias`, `aliases`, `alias`, `Alias`, `aliases`, `Assoc`.

## Control Flow
- The file is primarily item-level: declarations themselves create the compiler obligations under test.
- Annotated failing lines intentionally stop normal compilation with expected diagnostics.

## Dependencies
- Requires unstable feature gates: `inherent_associated_types`.

## Integration Points
- The source is expected to compile cleanly under compiletest.
- Inline `//~` annotations bind compiler diagnostics to exact source spans.
- The file feeds trait solving, projection normalization, associated item lookup, and diagnostic regression coverage.

## Risks
- Const evaluation and array-length use sites can expose ordering, overflow, or unevaluated-const regressions.
- Diagnostic wording and span placement are part of the test contract and can break the UI baseline even when semantics remain correct.
- Unstable feature gates mean the test may need updates when feature names, gates, or diagnostics evolve.

## Test/Build Signals
- Harness directives: `@ compile-flags: --crate-type=lib`, `@ check-pass`.
- Expected inline diagnostics: 1 marker(s), including `~^ WARN bounds on generic parameters in type aliases are not enforced`.

