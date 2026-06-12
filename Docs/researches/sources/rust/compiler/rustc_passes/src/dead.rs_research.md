# Research: sources/rust/compiler/rustc_passes/src/dead.rs

## Purpose
This file implements rustc's dead-code warning pass. It computes which local definitions are live, tracks special cases that should suppress or refine lints, and emits `dead_code` plus `dead_code_pub_in_binary` diagnostics for unused items, variants, fields, and associated items.

## Important APIs/data structures
`should_explore` classifies `DefKind`s whose bodies or children may reference other live code. `WorkItem` carries the `LocalDefId` plus whether liveness came from an `allow` or `expect` context. `MarkSymbolVisitor` is the liveness walker; it owns the worklist, scanned set, `live_symbols`, ignored derived trait map, typeck state, pattern state, and repr-field flags. `SeedWorklists` separates immediate seeds from deferred public or lint-allowed seeds. `DeadVisitor`, `DeadItem`, `ShouldWarnAboutField`, and `ReportOn` drive grouped lint emission. Provider functions expose `live_symbols_and_ignored_derived_traits` and `check_mod_deathness`.

## Control flow
`create_and_seed_worklist` starts from the entry function, reachable effective visibilities, `#[allow]/#[expect(dead_code)]`, lang or used-like attrs, `global_asm!`, `const _`, and unresolved trait impl items. `live_symbols_and_ignored_derived_traits` runs marking before and after deferred seeds so binaries can separately lint unused public items. `MarkSymbolVisitor::mark_live_symbols` repeatedly visits HIR nodes, using typeck results inside bodies to mark path, method, field, pattern, closure, const, trait, and impl references. After primary marking it revisits deferred trait impl and impl-item candidates once their trait and self type are live. `check_mod_deathness` then calls `lint_dead_codes` for the public-in-binary snapshot and the final dead-code snapshot.

## Dependencies
The pass depends on HIR visitors, `TyCtxt` queries, `TypeckResults`, effective visibility from privacy, codegen attributes, ADT metadata, layout queries for field heuristics, and diagnostics from `crate::errors`. It also consumes `rustc_middle::middle::dead_code` summary types.

## Integration points
`rustc_passes::lib::provide` installs this file's providers. Downstream consumers query `live_symbols_and_ignored_derived_traits`, while module checking invokes `check_mod_deathness`. The pass coordinates with `entry_fn`, `effective_visibilities`, lint levels, derive metadata, lang attributes, and codegen linkage annotations.

## Risks
The analysis is intentionally conservative and can over-mark items live, especially for trait impls, fields required by representation, used-like codegen attrs, or deferred public seeds. Typeck-tainted bodies abort liveness with the reported error guarantee. Incorrect propagation of `allow` versus `expect` would produce false `unfulfilled_lint_expectations` or missing dead-code diagnostics. Field lints rely on layout queries and special-casing for ZST positional fields and `PhantomData`.

## Test/build signals
Build signals are provider registration, successful HIR/typeck query execution, and lint output stability. Relevant tests are compiler UI tests around `dead_code`, unused fields, enum variants, derives with trivial field reads, `dead_code_pub_in_binary`, self-assignment diagnostics, and `#[expect(dead_code)]` behavior.
