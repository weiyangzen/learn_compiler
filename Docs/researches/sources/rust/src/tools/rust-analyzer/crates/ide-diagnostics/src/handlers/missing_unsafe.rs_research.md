# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/missing_unsafe.rs

## Purpose
This file reports unsafe operations outside an unsafe function/block and offers a fix to wrap an appropriate expression in an unsafe block.

## Important APIs/Data Structures
`missing_unsafe` consumes `hir::MissingUnsafe`. `display_unsafety_reason` maps `UnsafetyReason` to message text. `fixes`, `pick_best_node_to_add_unsafe_block`, and `needs_parentheses` implement the quick fix.

## Control Flow
The handler maps `UnsafeLint` to either hard error `E0133` or rustc lints `unsafe_op_in_unsafe_fn` and `deprecated_safe_2024`, formats the operation message, and attaches fixes. Fix generation is skipped for macro files, finds the nearest expression ancestor, climbs to a wrapping node that avoids method receivers, field receivers, references, and assignment LHS pitfalls, wraps it as `unsafe { ... }`, adds parentheses when expression-statement parsing requires them, and emits a replace edit.

## Dependencies
It depends on HIR unsafe diagnostic enums and `ExpandDatabase`, `ide_db::text_edit::TextEdit`, `SourceChange`, assist types, syntax AST matching, and crate fix helpers.

## Integration Points
This handler bridges borrow/type safety analysis with source edits. It must preserve expression behavior while adding an unsafe block around raw pointer derefs, unsafe calls, union fields, inline asm, mutable statics, and extern statics.

## Risks
Choosing the wrapping node is subtle because wrapping too small a node can change moves, method receiver behavior, assignment semantics, or reference semantics. Fixes are disabled for macro expansions because edits would not map cleanly.

## Test/Build Signals
Tests cover diagnostics for raw pointer deref, unsafe function/method calls, mutable and extern statics, safe address-of cases, safe and unsafe intrinsics, deprecated-safe behavior, and many quick-fix placement cases.
