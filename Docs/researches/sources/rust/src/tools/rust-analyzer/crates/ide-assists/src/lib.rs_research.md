# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/lib.rs

## Purpose

This file is the root of the `ide-assists` crate. It exposes the public `assists` query used by the IDE layer, documents assist design expectations, re-exports shared assist types, and registers all individual assist handlers in a single ordered list.

## Important APIs/Data Structures

- `assists(db, config, resolve, range) -> Vec<Assist>` is the public entry point for computing code assists for a file range.
- `AssistConfig`, `Assist`, `AssistId`, `AssistKind`, `AssistResolveStrategy`, `GroupLabel`, and `SingleResolve` are re-exported for callers and tests.
- `AssistContext` and `Assists` are crate-private glue types re-exported from `assist_context`.
- `handlers::Handler` is the uniform function signature for every assist handler: `fn(&mut Assists, &AssistContext<'_, '_>) -> Option<()>`.
- `handlers::all()` returns the ordered static slice of handlers.

## Control Flow

The public `assists` function constructs `hir::Semantics`, attaches the first edition for the requested file, builds an `AssistContext`, and creates an `Assists` accumulator with the requested resolve strategy. It then iterates over every handler from `handlers::all()`, allowing each handler to add zero or more assists to the accumulator. Finally, it returns `acc.finish()`, which applies filtering, ordering, and resolution behavior defined in the assist infrastructure.

The `handlers` module declares every handler module privately and then assembles the global list. Most handlers are listed alphabetically. A later section is manually sorted to tune priority when target ranges are equal; comments make this ordering policy explicit.

## Dependencies

The file depends on `hir::Semantics`, `ide_db::RootDatabase`, and `syntax::TextRange` at the crate entry-point level. It depends on local modules `assist_config`, `assist_context`, `utils`, and `tests` under `cfg(test)`. The handler registry depends on every module declared inside `handlers`, including the source files in this work item.

## Integration Points

All listed handler files integrate through this registry. The relevant entries for this work item are `unwrap_return_type::unwrap_return_type`, `unwrap_tuple::unwrap_tuple`, `unwrap_type_to_generic_arg::unwrap_type_to_generic_arg`, `wrap_return_type::wrap_return_type`, and `wrap_unwrap_cfg_attr::wrap_unwrap_cfg_attr`. The test harness in `tests.rs` calls the public `crate::assists` function for full integration tests and calls individual `Handler` functions for focused unit tests.

## Risks

The handler list is both a registration mechanism and a priority input. Adding, moving, or removing entries can change which assist appears first when multiple assists overlap. Because every handler runs for each assist query, handlers must keep applicability checks narrow and cheap. The file attaches the first edition before constructing the context; mismatches between editioned and uneditioned file IDs would affect semantic lookup and edits. The crate-level documentation describes UX constraints, so broad or noisy assists registered here can degrade the full IDE experience even if individually correct.

## Test/Build Signals

The main signals are integration tests in `tests.rs` that call `crate::assists`, especially assist ordering, filtering, and resolve-strategy tests. Generated doctests in `tests/generated.rs` also depend on this registry because `check_doc_test` finds assists by ID through the public `assists` function. Good validation commands are `cargo test -p ide-assists assist_order`, `cargo test -p ide-assists assist_filter_works`, `cargo test -p ide-assists various_resolve_strategies`, and the full `cargo test -p ide-assists` suite.
