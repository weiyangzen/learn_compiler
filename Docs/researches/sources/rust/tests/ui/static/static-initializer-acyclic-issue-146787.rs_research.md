# Research: sources/rust/tests/ui/static/static-initializer-acyclic-issue-146787.rs

## Purpose
This UI test captures static item semantics, extern item linkage, feature gate handling for `static-initializer-acyclic-issue-146787`. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 2 impls, 10 statics, 2 structs. Key names: `struct Foo`, `static Foo`, `impl Sync for Foo`, `static A`, `static B0`, `static B1`, `static C0`, `static C1`, `static C2`, `struct Bar`, `static u32`, `impl Sync for Bar`, `static BAR`, `static INT`. Important attributes/features: `feature(no_core)`. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
There is no runtime control flow; compiler behavior is driven by item declarations, attributes, imports, or parser/type-checker input. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `extern crate minicore`, `use minicore::*`. Crate-level or lint attributes affect compilation: `crate_type = "rlib"`, `feature(no_core)`, `no_std`, `no_core`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with const evaluation, item initialization, linkage, and static safety checks. The inline annotations define 3 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 3 inline expected-diagnostic marker(s), including `ERROR static initializer forms a cycle involving \`A\``, `ERROR static initializer forms a cycle involving \`B0\``, `ERROR static initializer forms a cycle involving \`C0\``. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
