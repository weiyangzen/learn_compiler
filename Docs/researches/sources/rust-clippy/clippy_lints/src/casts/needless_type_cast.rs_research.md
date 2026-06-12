# Research: sources/rust-clippy/clippy_lints/src/casts/needless_type_cast.rs

## Purpose

`needless_type_cast.rs` implements `NEEDLESS_TYPE_CAST`, finding explicit numeric type annotations on bindings that make later casts to the same type redundant.

## Important APIs/Data Structures

The entry point is `check(cx, body)`. Important structures are `BindingInfo` and `UsageInfo`. Helpers collect bindings from `let` statements and `let` expressions, detect unsafe or generic-return initializers, inspect generic contexts, and walk receiver paths.

## Control Flow

`check` scans a body without entering closures, records numeric bindings with explicit types and safe, non-generic initializers, sorts them by type span, and then checks each binding's uses. Usage analysis decides whether the binding is only cast back to its declared type in contexts where removing the type annotation and casts is safe, avoiding generic calls, unsafe blocks, inference-sensitive receiver chains, and contexts that rely on explicit numeric suffixes.

## Dependencies

Dependencies include Clippy diagnostics, `Sugg`, expression visitors, `FxHashMap`, rustc HIR body, pattern, block, expression, and node types, type visitability APIs, spans, and the parent lint constant.

## Integration Points

The casts dispatcher runs this at `check_body`, because the lint needs whole-body binding and usage information rather than a single cast expression.

## Risks

Risks are type inference changes and method-resolution changes after removing annotations or casts. Much of the file is dedicated to identifying generic, unsafe, receiver-path, and literal contexts where the transformation could be wrong.

## Test/Build Signals

Build signals are successful use of HIR visitors and parent-node traversal. Tests should cover simple redundant casts, generic functions/methods, unsafe initializers, closures, receiver chains, numeric literals with suffixes, let expressions, loops/breaks, and method resolution dependent on receiver type.
