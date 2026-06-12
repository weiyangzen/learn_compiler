# Research: sources/rust/tests/ui/span/regions-escape-loop-via-vec.rs

## Purpose
This UI test captures diagnostic span precision, borrow checking, region inference for `regions-escape-loop-via-vec`. The leading source comment states: The type of `y` ends up getting inferred to the type of the block. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 2 functions. Key names: `function broken`, `function main`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `broken`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. Its integration point is diagnostic rendering: byte spans, labels, and suggestions must stay aligned with the annotated source. The inline annotations define 4 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Small formatting or parser recovery changes can shift primary spans, labels, or machine-applicable suggestions. Borrow checker and drop-order refinements can move the reported lifetime boundary or change which value is considered live. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 4 inline expected-diagnostic marker(s), including `ERROR cannot use \`x\` because it was mutably borrowed`, `ERROR cannot use \`x\` because it was mutably borrowed`, `^ ERROR \`z\` does not live long enough`, `ERROR cannot use \`x\` because it was mutably borrowed`.
