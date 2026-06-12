# Research: sources/rust/src/tools/rust-analyzer/crates/hir-expand/src/change.rs

## Purpose
This file defines a transactional change object that applies source database changes together with proc-macro metadata updates. It bridges base database file/crate-root changes and `hir-expand`'s proc-macro storage input.

## Important APIs/Data Structures
- `ChangeWithProcMacros` contains a `base_db::FileChange` and an optional `ProcMacrosBuilder`.
- `apply` applies the source change first, receives the crate ID remapping, builds proc macro data if provided, and stores it in the database with high durability.
- `change_file`, `set_crate_graph`, `set_proc_macros`, and `set_roots` are forwarding mutators used to build the transaction.

## Control Flow
Users construct a default change, mutate its source roots/files/crate graph/proc macros, then call `apply`. Source changes are applied before proc macros because proc macro construction needs the new crate ID map. If proc macros are supplied without a crate graph change, `apply` expects a crate ID map and panics with a clear message.

## Dependencies
The file depends on `base_db::{FileChange, CrateGraphBuilder, SourceRoot}`, Salsa durability, `span::FileId`, `triomphe::Arc`, local `ExpandDatabase`, and `proc_macro::ProcMacrosBuilder`.

## Integration Points
The database input `ExpandDatabase::proc_macros` is updated here through `set_proc_macros_with_durability`. Higher-level loader or test infrastructure can use `ChangeWithProcMacros` instead of separately coordinating file/crate graph changes and proc macro expansion data.

## Risks
The ordering of source changes before proc macro updates is essential. Supplying proc macro data without updating the crate graph is invalid because the builder needs remapped crate IDs. High durability reduces recomputation for proc macros but stale input bugs would have broad effects because proc macro expansion queries depend on this input indirectly.

## Test/Build Signals
There are no local tests. Compile-time checks cover database method availability. Integration tests that reload crate graphs, file contents, roots, and proc macros together are the main behavioral signal.
