# Research: sources/rust/src/tools/rust-analyzer/crates/hir-expand/src/proc_macro.rs

## Purpose

This file defines the procedural macro loading and expansion abstraction used by `hir-expand`. It stores loaded proc macros per crate, exposes name-resolution listings, and provides a compact `CustomProcMacroExpander` handle that turns macro invocations into token-tree expansions or structured expansion errors.

## Important APIs/Data Structures

- `ProcMacroKind` classifies custom derive, function-like bang, and attribute macros.
- `ProcMacroExpander` is the trait implemented by the proc-macro backend; `expand` receives input token trees, optional attribute args, environment, spans, and current directory.
- `ProcMacroExpansionError` distinguishes macro panics from system/server failures.
- `ProcMacro`, `CrateProcMacros`, `ProcMacrosBuilder`, and `ProcMacros` store proc-macro metadata and lookup tables.
- `CustomProcMacroExpander` stores either a proc-macro index or sentinel IDs for missing, disabled, and attribute-expansion-disabled states.
- `proc_macros_for_crate` queries the database-wide proc-macro map for a crate.

## Control Flow

`ProcMacrosBuilder::insert` accepts load results keyed by `CrateBuilderId`, sorts successful macro lists by name and kind for incrementality, wraps the result in `Arc<CrateProcMacros>`, and stores it. `build` maps builder crate IDs to actual `Crate` IDs using `CratesIdMap`.

Name resolution calls `CrateProcMacros::list`, which converts each loaded macro into a `Name`, `CustomProcMacroExpander` index, and disabled flag. Expansion calls `CustomProcMacroExpander::expand`. Sentinel IDs immediately return an empty token tree plus the corresponding `ExpandError`. Normal IDs fetch the crate proc-macro list from the database, bounds-check the index, gather the invoking crate environment and proc-macro cwd, and call the backend expander. System errors from attribute macros keep the original item token tree with an error, while other system errors and panics return an empty expansion with a proc-macro panic error.

## Dependencies

The file depends on `base_db` crate IDs, environments, crate maps, and loading errors; `span::Span`; `intern::Symbol`; `rustc_hash::FxHashMap`; `triomphe::Arc`; and local `ExpandDatabase`, token-tree, and expansion error types. The expander trait requires `Send`, `Sync`, `RefUnwindSafe`, and `Any` for backend integration and equality.

## Integration Points

`MacroDefKind::ProcMacro` in `lib.rs` stores `CustomProcMacroExpander` handles from this file. Name resolution uses `CrateProcMacros::list` to discover proc macro names. Expansion code uses `CustomProcMacroExpander::expand` to invoke the backend while preserving rust-analyzer's token-tree and span abstractions.

## Risks

Proc-macro indexes depend on the sorted loaded list, so all producers and consumers must share the same ordering. Missing map entries and out-of-bounds indexes are treated as internal errors. Attribute macro system failures intentionally preserve the item, which reduces downstream breakage but can mask partial expansion behavior. Disabled and missing sentinel values are encoded as reserved `u32` values, so constructors guard against accidental collision.

## Test/Build Signals

Relevant signals are proc-macro loading tests, disabled proc-macro tests, attribute macro error recovery tests, and incremental rebuild tests where proc-macro order changes. A successful `hir-expand` build validates trait object bounds and proc-macro metadata wiring.
