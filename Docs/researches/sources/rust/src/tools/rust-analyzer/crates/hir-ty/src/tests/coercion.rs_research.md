# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/tests/coercion.rs

## Purpose
This test module verifies coercion and adjustment behavior across let bindings, branches, matches, returns, closures, coroutines, assignments, function-item/function-pointer conversions, closure-to-fn-pointer conversion, unsizing, dyn object coercions, overloaded operations, indexing, and regressions.

## Important APIs/Data Structures
- It imports shared helpers `check`, `check_no_mismatches`, and `check_types`.
- Fixtures use annotation comments for expected mismatches, inferred types, and adjustment sequences.
- Many tests enable minicore features such as `coerce_unsized`, `deref`, `index`, `slice`, `from`, `future`, and operator traits.

## Control Flow
Each test passes a Rust fixture to the shared harness. The harness runs inference and compares either absence of mismatches, exact inferred types, or exact adjustment lists. Cases are grouped around specific coercion sites: block expressions, let statements, if/match branch merging, return/yield, array/tuple elements, assignment/destructuring assignment, method/operator argument adjustment, and unsize paths.

## Dependencies
The file depends on the central test harness plus the inference/coercion implementation under test. Fixtures depend on minicore definitions for traits like `CoerceUnsized`, `Unsize`, `Deref`, `From`, `Index`, `IndexMut`, `PartialEq`, and `AddAssign`.

## Integration Points
This is a broad integration suite for type inference, adjustment recording, autoderef/autoref, trait solving, unsizing, dyn object construction, branch least-upper-bound logic, and diagnostics.

## Risks
Range-based adjustment annotations are fragile. Some tests document known incompleteness, including an ignored APIT unsizing case where rustc emits an error but rust-analyzer currently does not. Solver changes can alter inferred unknowns, adjustment order, or mismatch locations.

## Test/Build Signals
The module includes many regression tests, including dyn coercion in block-local impls, function item arrays, const generic array-to-vec inference, and async function return coercion. Passing this file is a strong signal that coercion behavior remains stable.
