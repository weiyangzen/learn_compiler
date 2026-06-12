# Research: sources/rust/tests/ui/traits/issue-90662-projection-caching.rs
## Purpose
This Rust UI test exercises regression coverage in `sources/rust/tests/ui/traits/issue-90662-projection-caching.rs`. Its expected harness mode is check-pass, so the file is primarily a regression fixture for compiler behavior rather than a reusable library module. An in-file comment frames the scenario as: Regression test for issue #90662

## Important APIs/Data Structures
- Line 14: `trait HasProvider`.
- Line 15: `trait Provider`.
- Line 16: `type Interface`.
- Line 19: `trait Repository`.
- Line 20: `trait Service`.
- Line 22: `struct DbConnection`.
- Line 24: `type Interface`.
- Line 27: `struct RepositoryImpl`.
- Line 29: `type Interface`.
- Line 32: `struct ServiceImpl`.
- Line 34: `type Interface`.
- Line 37: `struct TestModule`.
- Line 42: `fn main`.
- Line 23: `impl <M> Provider<M> for DbConnection`.
- Line 28: `impl <M: HasProvider<DbConnection>> Provider<M> for RepositoryImpl`.
- Line 33: `impl <M: HasProvider<dyn Repository>> Provider<M> for ServiceImpl`.
- Line 38: `impl HasProvider<<DbConnection as Provider<Self>>::Interface> for TestModule`.
- Line 39: `impl HasProvider<<RepositoryImpl as Provider<Self>>::Interface> for TestModule`.
- Line 40: `impl HasProvider<<ServiceImpl as Provider<Self>>::Interface> for TestModule`.
- Line 16: associated or free item `Interface`.
- Line 24: associated or free item `Interface`.
- Line 29: associated or free item `Interface`.
- Line 34: associated or free item `Interface`.
- Line 42: associated or free item `main`.

## Control Flow
- Execution or type checking enters `main` at line 42, where the fixture instantiates the relevant obligations.
- Dyn-object construction or coercion forces object-safety, vtable, or unsizing checks.
- Generic parameters are instantiated through impls/functions so inference and well-formedness can be observed.
- The fixture should type-check or run through the UI harness without annotated compiler diagnostics.

## Dependencies
- Revision directive `//@ revisions: old next` runs the same source under multiple configurations.

## Integration Points
- Integrated through Rust UI test harness path conventions under `tests/ui/traits`; sibling `.stderr`, `.stdout`, or revision output files provide golden output when present.
- Uses UI revisions to compare behavior across solver modes or feature configurations from the same source body.

## Risks
- Diagnostic wording, span placement, and suggestion text are part of the contract for compile-fail UI tests and can break golden files even when semantics are unchanged.

## Test/Build Signals
- Harness directive: `//@ revisions: old next`.
- Harness directive: `//@[next] compile-flags: -Znext-solver=coherence`.
- Harness directive: `//@ check-pass`.
- Inferred test mode: `check-pass`.
- No inline `//~` diagnostics were found, so successful checking/running is the primary signal.
