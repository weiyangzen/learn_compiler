# Research: sources/rust/tests/ui/static/static-priv-by-default2.rs

## Purpose
This UI test captures default item behavior, static item semantics, extern item linkage for `static-priv-by-default2`. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 4 functions, 2 mods, 2 statics. Key names: `mod child`, `mod childs_child`, `static private`, `static public`, `function foo`, `function test1`, `function test2`, `function main`. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `foo`, `test1`, `test2`. Inline `//~` annotations mark the diagnostic points that the UI harness must match.

## Dependencies
Explicit dependencies/imports: `extern crate static_priv_by_default`, `use child::childs_child::private`, `use child::childs_child::public`, `use static_priv_by_default::private`, `use static_priv_by_default::public`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with const evaluation, item initialization, linkage, and static safety checks. The inline annotations define 2 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 2 inline expected-diagnostic marker(s), including `^ ERROR: static \`private\` is private`, `^ ERROR: static \`private\` is private`.
