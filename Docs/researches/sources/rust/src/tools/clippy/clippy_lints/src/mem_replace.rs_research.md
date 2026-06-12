# Research: sources/rust/src/tools/clippy/clippy_lints/src/mem_replace.rs

## Purpose
Implements lints around `std::mem::replace`, `mem::take`, and option replacement idioms, steering code toward clearer standard helpers when a value is replaced with a default or `None`.

## Important APIs/Data Structures
Defines the lint pass and check helpers for replacement expressions, including recognition of `mem::replace`, `Option::take`, and default-value construction patterns.

## Control Flow
The pass inspects call expressions, resolves callee paths, classifies the replacement argument, checks MSRV for newer helper APIs, and emits suggestions such as `mem::take`, `Option::take`, or direct assignment-style alternatives.

## Dependencies
Depends on rustc HIR expression/type information, Clippy diagnostic/source helpers, path-resolution utilities, MSRV gates where applicable, and lint constants declared in the same module.

## Integration Points
Registered as a Clippy late lint pass outside the `matches` dispatcher. It participates in method/expression linting by resolving standard-library APIs and emitting machine-applicable suggestions when spans are reliable.

## Risks
Replacement suggestions can change drop order, borrowing, or trait dispatch if callee resolution or default-value detection is too broad. MSRV checks and macro-span applicability are important safeguards.

## Test/Build Signals
UI tests should exercise each replacement idiom, macro contexts, MSRV boundaries, borrow-sensitive cases, and suggestion applicability. Build signals include rustc HIR and path-resolution API compatibility.
