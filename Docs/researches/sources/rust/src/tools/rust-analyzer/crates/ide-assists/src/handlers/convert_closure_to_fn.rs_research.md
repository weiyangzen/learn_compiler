# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/convert_closure_to_fn.rs

## Purpose
This handler converts a closure expression into a free-standing `fn`, turning closure parameters and captured variables into function parameters and updating call sites to pass captured values explicitly.

## Important APIs/Data Structures
- `convert_closure_to_fn(acc, ctx)` performs the full refactoring.
- `compute_closure_type_params` extracts generic type/const parameters and needed where predicates from containing items/impls.
- `wrap_capture_in_deref_if_needed`, `capture_as_arg`, `peel_ref`, and `peel_blocks_and_refs_and_parens` preserve capture semantics at usage and call sites.
- `handle_calls` and `handle_call` append capture arguments to closure invocations.
- `ClosureCapture`, `CaptureKind`, `HirDisplay`, `FileRangeWrapper`, `FileReferenceNode`, and `SourceChangeBuilder` are central semantic/editing structures.

## Control Flow
The handler requires the cursor inside the closure parameter list and determines whether the closure is bound by a `let` pattern, giving the generated function the closure variable name or `fun_name`. It resolves the closure callable type, parameter and return types, async/generator modifiers, captured items, and generic parameters. During edit registration it creates function parameters for explicit closure params and captures, rewrites capture usages inside the body to refer to the new parameters, constructs a `fn` with inferred return type and selected generics/where clauses, replaces either the whole `let` declaration or just the closure expression, inserts the new function at an enclosing statement/block location, and updates call sites by appending capture arguments.

## Dependencies
The file depends heavily on HIR closure typing/capture analysis, usage search through `Definition`, source database text access, syntax factories/editors, AST pointer remapping, and formatting helpers such as indentation and trivia skipping. It also uses `stdx::format_to` for building argument insertion text.

## Integration Points
The assist is registered as `refactor_rewrite("convert_closure_to_fn")`. It may edit call sites in files reported by semantic usage search, but capture-usage rewrites inside the closure body are limited to the current file and skip macro-origin captures. It integrates with rust-analyzer's type display machinery to print parameter and return types in the current module.

## Risks
This is a complex semantic refactor. Capture kinds, autoderef behavior, mutable/shared references, `self` captures, async/generator return types, generic bounds, macro-origin usages, and multiline call formatting can all affect correctness. The file contains FIXME notes around configurable `self` naming, formatting closures nested inside closures, and text-based call argument insertion.

## Test/Build Signals
The colocated tests cover conversion of named and unnamed closures, captures by shared/mutable reference or move, generic parameters and where clauses, async and generator blocks, call-site updates, indentation, and non-applicability outside the parameter-list target. These tests are the main build signal because the handler depends on semantic HIR data and precise syntax edits.
