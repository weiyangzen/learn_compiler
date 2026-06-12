# Research: sources/rust/tests/ui/specialization/non-defaulted-item-fail.rs

## Purpose
This UI test captures specialization/default impl selection, default item behavior, const evaluation and const contexts for `non-defaulted-item-fail`. The leading source comment states: Test that attempting to override a non-default method or one not in the parent impl causes an error. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 4 consts, 5 functions, 6 impls, 1 trait, 4 type aliass. Key names: `trait Foo`, `type alias Ty`, `const CONST`, `function foo`, `impl Foo for Box<T>`, `type alias Ty`, `const CONST`, `function foo`, `impl Foo for Box<i32>`, `impl Foo for Box<i64>`, `type alias Ty`, `const CONST`, `function foo`, `impl Foo for Vec<T>`, and 6 more. Important attributes/features: `feature(specialization, associated_type_defaults)`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `foo`, `foo`, `foo`, `foo`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `feature(specialization, associated_type_defaults)`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The inline annotations define 6 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 6 inline expected-diagnostic marker(s), including `^ error: \`Ty\` specializes an item from a parent \`impl\`, but that item is not marked \`default\``, `^ error: \`CONST\` specializes an item from a parent \`impl\`, but that item is not marked \`default\``, `^ error: \`foo\` specializes an item from a parent \`impl\`, but that item is not marked \`default\``, `^ error: \`Ty\` specializes an item from a parent \`impl\`, but that item is not marked \`default\``, `^ error: \`CONST\` specializes an item from a parent \`impl\`, but that item is not marked \`default\``, `^ error: \`foo\` specializes an item from a parent \`impl\`, but that item is not marked \`default\``. Feature-gate attributes mean the test usually requires a nightly compiler configuration in the UI suite.
