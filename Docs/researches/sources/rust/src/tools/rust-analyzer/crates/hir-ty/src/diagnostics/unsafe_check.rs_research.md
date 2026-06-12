# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/diagnostics/unsafe_check.rs

## Purpose
`unsafe_check.rs` detects unsafe operations inside bodies and reports operations that are not enclosed in an unsafe block. It also exposes lower-level enumeration helpers for unsafe operations and tracks deprecated safe calls for edition-related linting.

## Important APIs/Data Structures
- `MissingUnsafeResult` contains unsafe expressions/patterns, whether the enclosing function is unsafe, and deprecated safe calls.
- `missing_unsafe(db, def)` is the main diagnostic entrypoint.
- `UnsafetyReason` classifies unsafe operations: union field access, unsafe function call, inline asm, raw pointer deref, mutable static, and extern static.
- `InsideUnsafeBlock` records whether an operation is inside an unsafe block.
- `unsafe_operations_for_body` and `unsafe_operations` enumerate unsafe operations through callbacks.
- `UnsafeVisitor` walks expressions and patterns while tracking resolver scope, unsafe-block state, assignment state, union destructuring, target features, edition, and target-specific safety.

## Control Flow
`missing_unsafe` determines whether the body owner is an unsafe function, builds an `UnsafeVisitor`, walks the root expression, and, for safe functions, also checks parameter patterns. Visitor callbacks collect operations only when `InsideUnsafeBlock::No`.

`walk_expr` handles unsafe calls, unsafe function pointers, path reads of unsafe statics, raw pointer dereferences, assignments through union fields, inline asm operands, unsafe blocks, blocks, matches, lets, and closures. `walk_pat` detects union destructuring reads and paths to unsafe statics. Scope-sensitive patterns and paths update the resolver to the relevant inner scope before walking.

`check_call` delegates function-call safety to utility logic that accounts for target features, edition, and target-specific safe target-feature behavior. `mark_unsafe_path` resolves value paths and flags mutable statics and extern statics that are not explicitly safe.

## Dependencies
- `hir_def` supplies bodies, expression stores, paths, statements, patterns, function/static signatures, rawness, resolver APIs, and IDs.
- `InferenceResult` supplies expression types, method resolution, field resolution, and pattern types.
- `utils` supplies unsafe-call and target-feature safety classification.
- `TargetFeatures` describes enabled target features for the containing function.
- `next_solver` type kinds are used to identify function definitions, function pointers, and raw pointers.

## Integration Points
- Re-exported through `diagnostics.rs` as `missing_unsafe`, `unsafe_operations`, `unsafe_operations_for_body`, `InsideUnsafeBlock`, and `UnsafetyReason`.
- Diagnostics consumers use `MissingUnsafeResult` to decide whether to emit hard missing-unsafe errors or unsafe-operation-in-unsafe-function lints.
- Inline asm handling distinguishes `asm!` from forms that do not require the same unsafe treatment.
- Target-feature checks integrate with function attributes and target data when classifying calls.

## Risks
- The visitor must preserve and restore `inside_unsafe_block`, `inside_assignment`, and `inside_union_destructure` carefully around recursive walks.
- Resolver scope updates are required for paths in nested expressions and patterns; missing updates can misclassify statics.
- Raw reference creation has special cases for statics, deref place expressions, and union-field chains.
- Function parameter pattern checking is intentionally skipped for unsafe functions because unsafe blocks cannot wrap parameters.
- The edition is currently taken from the enclosing crate rather than each call span.

## Test/Build Signals
- Build success verifies expression, pattern, resolver, inference, and target-feature APIs remain aligned.
- Tests should cover unsafe function calls, unsafe function pointers, raw pointer deref, mutable statics, unsafe extern statics, safe extern statics, inline asm, unsafe blocks, union field reads, union assignments, and union destructuring patterns.
- Edition and target-feature tests are important because call safety depends on both.
