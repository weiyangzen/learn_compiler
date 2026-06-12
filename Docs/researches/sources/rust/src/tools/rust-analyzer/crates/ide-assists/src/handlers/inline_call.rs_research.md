# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/inline_call.rs

## Purpose
This file implements two function inlining assists: `inline_call`, which replaces a single function or method call with the callee body, and `inline_into_callers`, which attempts to inline a selected function into all callers and remove the definition when every usage is handled. The implementation preserves evaluation order by emitting `let` statements when direct argument substitution is unsafe.

## Important APIs/Data Structures
- `inline_call(acc, ctx)` handles a single call site.
- `inline_into_callers(acc, ctx)` handles all references to a selected function.
- `CallInfo` normalizes free function calls and method calls into a callable AST node, argument list, optional generic args, and caller crate.
- `get_fn_params` pairs AST parameter patterns and types with HIR parameters, including synthetic handling for `self` as `this`.
- `inline` performs the core body transformation and returns the replacement expression.
- `split_refs_and_uses` separates actual name references from import use trees and is shared by `inline_type_alias`.
- Helpers `is_in_type_path` and `path_expr_as_record_field` prevent invalid `Self` replacements and support record shorthand expansion.

## Control Flow
For a single call, the handler finds a `NameRef`, converts it into `CallInfo`, resolves the target function or method, fetches the source body and parameter list, rejects recursive inlining inside the callee source range, verifies argument count, then replaces the call expression with `inline(...)`.

For all-callers inlining, the handler starts from a function name definition, collects usages, rejects recursive functions by searching within the function body, and then groups edits per file. Each file's references are split into call sites and use imports. It skips call sites inside macro files and nested call sites that would overlap outer replacements. If all usages in a file are replaced, simple imports are removed. If all files are fully handled, the original function definition is deleted.

The `inline` routine clones or prettifies the callee body, maps parameter usages, collects `self` usages, replaces `Self` type keywords with the concrete impl self type when inlining outside the impl, detects local-name conflicts, and decides per argument whether to substitute directly or introduce a `let`. Literals, closures with a single expression use, and simple local name arguments can be inlined directly; other arguments become `let` statements. It applies generic substitution with `PathTransform::function_call`, wraps async functions in `async move`, adjusts indentation, and returns either a tail expression, parenthesized block, or block expression depending on context.

## Dependencies
The file uses HIR function and parameter APIs, usage search, semantic type info, macro expansion/prettification, import removal, path transforms, and syntax editing. It also uses `itertools::izip`, `Either`, `BTreeSet`, and rust-analyzer cov-mark instrumentation for branch coverage.

## Integration Points
Both assists use `AssistId::refactor_inline`. They integrate with cross-file editing by calling `builder.edit_file` and maintaining one `SyntaxEditor` per file. Import cleanup uses `remove_use_tree_if_simple`. Macro-expanded definitions are prettified through `prettify_macro_expansion` so expansions can be inserted into normal source text.

## Risks
Inlining is syntax and semantics heavy. The code has explicit exclusions for recursive functions, wrong argument counts, macro call parameters, nested overlapping calls, and some non-simple parameter patterns. Evaluation order and borrowing are approximated with let insertion and special `self` rewriting; edge cases can still require manual cleanup. Generic substitution and `Self` replacement depend on scope lookup and AST shape. Cross-file all-callers inlining may leave the function definition in place if any usage cannot be replaced.

## Test/Build Signals
The large embedded test module covers argument side effects, multiple statements, return expressions, recursive rejection, wrong argument counts, method calls and self receivers, async functions, generic calls, record-field shorthand, nested calls, import removal, macros, closures, literals, indentation, and all-callers behavior. Cov marks document important negative and special branches.
