# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/unnecessary_async.rs

## Purpose
This handler removes `async` from functions whose bodies contain no `.await`, and removes `.await` from call sites that reference the function. It is implemented as a quick fix and has a comment noting it would fit better as a diagnostic lint.

## Important APIs/Data Structures
The entry point is `unnecessary_async(acc, ctx)`. Helpers are `find_all_references` and `find_await_expression`. It uses `ast::Fn`, `ast::AwaitExpr`, `NameRef`, `Definition`, `FileReference`, `FileReferenceNode`, `full_path_of_name_ref`, `TextRange`, and `EditionedFileId`.

## Control Flow
The assist finds a function and requires the cursor to be on the `async` token. It rejects functions whose body contains any await expression and rejects methods in trait impls. It computes a deletion range covering `async` plus following whitespace. The edit removes that range. If the function resolves to a HIR definition, it searches all usages, keeps name references, maps each reference to an enclosing await expression for function calls or method calls, and removes both the await token and preceding dot.

## Dependencies
The handler depends on semantic definition resolution and usage search across files. It also depends on syntax helper `full_path_of_name_ref` to distinguish path calls from method calls when locating `.await`.

## Integration Points
The assist registers as `AssistId::quick_fix("unnecessary_async")`. It can edit multiple references by using usage search, but the edit builder shown here applies replacements by text range without filtering visible file IDs in the helper beyond what the usage API returns.

## Risks
Removing async changes the function return type from a future to the body value, so this is only safe under the handler's simplified condition and matching call-site `.await` removals. References not expressed as direct calls or method calls with `.await` are ignored. Cross-file editing and macro-origin await expressions rely on `original_ast_node`. Trait impl methods are rejected because signature compatibility matters.

## Test/Build Signals
Tests cover empty functions, whitespace removal, functions with non-await calls, rejection when body contains await including nested await, call-site await removal, module-scoped references, inner versus outer await placement, method calls, cursor position rejection, and async trait method rejection.
