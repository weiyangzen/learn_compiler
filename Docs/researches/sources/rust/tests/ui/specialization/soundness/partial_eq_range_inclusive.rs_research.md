# Research: sources/rust/tests/ui/specialization/soundness/partial_eq_range_inclusive.rs

## Purpose
This UI test captures specialization/default impl selection, borrow checking for `partial_eq_range_inclusive`. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 3 functions, 2 impls, 1 struct. Key names: `struct Evil`, `impl PartialEq for Evil<'a, 'b>`, `function eq`, `impl PartialOrd for Evil<'a, 'a>`, `function partial_cmp`, `function main`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `eq`, `partial_cmp`. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
Explicit dependencies/imports: `use std::cell::RefCell`, `use std::cmp::Ordering`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. It integrates with trait selection, coherence, associated item normalization, and feature-gate paths for specialization. The expected contract is successful compilation and execution under compiletest.

## Risks
Trait solver or coherence changes can alter which impl is selected or whether an overlap is accepted. Borrow checker and drop-order refinements can move the reported lifetime boundary or change which value is considered live.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults.
