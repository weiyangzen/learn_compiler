# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/term_search.rs

## Purpose
This handler offers generated replacement expressions for `todo!()` and `unimplemented!()` based on the expected type at the macro call. It uses HIR term search to synthesize candidate terms from local variables, constructors, fields, constants, functions, and known definitions.

## Important APIs/Data Structures
The entry point is `term_search(acc, ctx)`. It uses `ast::MacroCall`, `FamousDefs`, `TermSearchCtx`, `TermSearchConfig`, `hir::term_search::term_search`, `GroupLabel`, and `AssistId::generate`. Candidate paths are converted to source with `gen_source_code`.

## Control Flow
The assist finds a macro call, resolves it semantically, and checks that it is the core `todo` or `unimplemented` macro. It obtains the parent expression's adjusted type as the search goal. A `TermSearchCtx` is built with the current semantic scope, target type, and configuration options for fuel and borrow checking. Each term-search result is formatted into source code with path configuration, deduplicated with `unique`, and added as a grouped assist replacing the entire macro call range.

## Dependencies
The handler depends on semantic macro resolution, famous definitions, type inference, term-search engine APIs, path display configuration, and `itertools::Itertools` for deduplication. It uses a formatter fallback that renders unresolved subgoals as `todo!()`.

## Integration Points
All generated candidates are grouped under the `"Term search"` label. The assist is controlled by `ctx.config.term_search_fuel` and `ctx.config.term_search_borrowck`, which lets rust-analyzer settings tune search breadth and borrow-check awareness.

## Risks
Term search can produce multiple candidates and is bounded by fuel, so results are heuristic rather than complete. Source generation can fail for candidates whose paths cannot be rendered in the current scope. The assist only applies when the macro semantically resolves to core `todo`/`unimplemented`, not arbitrary macros with the same text.

## Test/Build Signals
Tests cover local variable completion, macro calls with messages, unimplemented variants, struct fields, enums with generics and defaults, newtypes, shadowing, booleans, functions requiring references, tuples, tuple structs, and associated items.
