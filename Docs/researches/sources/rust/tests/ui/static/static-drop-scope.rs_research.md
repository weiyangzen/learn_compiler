# Research: sources/rust/tests/ui/static/static-drop-scope.rs

## Purpose
This UI test captures static item semantics, drop order and destructors, const evaluation and const contexts for `static-drop-scope`. It is primarily an expected-diagnostic test with inline error annotations.

## Important APIs/Data Structures
Declared Rust items include 6 consts, 4 functions, 1 impl, 1 static, 1 struct. Key names: `struct WithDtor`, `impl Drop for WithDtor`, `function drop`, `static EARLY_DROP_S`, `const EARLY_DROP_C`, `const fn`, `function const_drop`, `const fn`, `function const_drop2`, `const EARLY_DROP_C_OPTION`, `const HELPER`, `const EARLY_DROP_C_OPTION_CONSTANT`, `function main`. Static items are central data structures; their initializer types, lifetimes, and address/value use are the main compiler inputs.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `drop`, `const_drop`, `const_drop2`. Inline `//~` annotations mark the diagnostic points that the UI harness must match. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with const evaluation, item initialization, linkage, and static safety checks. The inline annotations define 6 expected diagnostic marker(s), making stderr matching the main contract.

## Risks
Const-eval, promotion, and unsafe-checking rules for statics can change both acceptance and lint levels. Borrow checker and drop-order refinements can move the reported lifetime boundary or change which value is considered live. Because expected diagnostics are inline, adding or removing lines near annotated expressions requires corresponding annotation review.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. The file contains 6 inline expected-diagnostic marker(s), including `^ ERROR destructor of`, `^ ERROR destructor of`, `^ ERROR destructor of`, `^ ERROR destructor of`, `^ ERROR destructor of`, `^ ERROR destructor of`.
