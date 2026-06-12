# Research: sources/rust/compiler/rustc_query_impl/src/handle_cycle_error.rs

## Purpose

`handle_cycle_error.rs` contains query-specific recovery and diagnostics for query cycles. Most queries use the default fatal cycle diagnostic, while selected queries synthesize fallback values or emit more useful recursive-type and recursive-coroutine errors.

## Important APIs and Data Structures

- `default()` emits a `Diag` and raises fatal compilation.
- `fn_sig()` delays the cycle as a bug and returns an error function signature with the observed arity.
- `check_representability()` and `check_representability_adt_ty()` route recursive type representability cycles to `recursive_type_error()`.
- `variances_of()` returns bivariant fallback variances after delaying the cycle diagnostic.
- `layout_of()` recognizes recursive coroutine layout cycles and emits E0733 when possible.
- `search_for_cycle_permutation()` rotates cycle frames to find a diagnostic-friendly arrangement.
- `recursive_type_error()` emits E0072 and builds boxing suggestions.
- `find_item_ty_spans()` searches HIR type syntax for spans that participate in recursive field cycles.

## Control Flow

Cycle execution enters from `execution.rs` through the query vtable's `handle_cycle_error_fn`. The default path emits the prebuilt cycle diagnostic. Specialized handlers inspect `Cycle.frames` and `TaggedQueryKey` variants to identify known situations. Representability cycles collect field and item IDs, then fatal with E0072. Layout cycles scan permutations for recursive closure/coroutine layout frames, label recursive calls, and otherwise fall back to the generic cycle error.

## Dependencies

The file depends on `TaggedQueryKey`, `Cycle`, `TyCtxt`, HIR nodes, `DefKind`, `Res`, type/layout structures, diagnostic builders, error codes, spans, and `job::create_cycle_error()` for fallback cycle formatting.

## Integration Points

`query_impl.rs` wires query modifiers to these functions by name. `execution.rs` invokes the selected handler when active-query waiting or single-threaded recursion reports a cycle. Diagnostics produced here are part of user-facing errors for recursive type definitions, recursive async/coroutine layouts, variance fallback, and function signature recovery.

## Risks

Handlers inspect concrete `TaggedQueryKey` variants, so query renames or key-shape changes can silently weaken diagnostics. The representability path assumes it can map cycle frames back to fields and parent ADTs. Span search for suggestions is heuristic and can fall back to boxing a whole field. Some handlers deliberately delay bugs and return error values; returning a too-specific fallback could mask later compiler invariants.

## Test and Build Signals

Signals include UI tests for E0072 recursive types, E0733 recursive async/coroutine layout, generic cycle diagnostics, nested cycle diagnostics, variance fallback behavior, and compiler debug assertions around HIR node kinds and tagged query keys.
