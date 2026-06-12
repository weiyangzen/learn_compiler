# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/test_db.rs

## Purpose

This file defines `TestDB`, the Salsa database used by `hir-def` tests. It wires source database storage, crate maps, event logging, fixture mutability, and helper methods for locating modules and block def maps at file positions.

## Important APIs and data structures

- `TestDB` stores Salsa storage, shared files, crate maps, event buffer, and a nonce.
- `Default` initializes proc attribute macro expansion, empty crate lists, library/local roots, and crate graph builder state.
- `SourceDatabase` implementation delegates file text, source root, crate map, and nonce/revision operations to `base_db::Files`.
- Helpers include `fetch_test_crate`, `module_for_file`, `module_at_position`, `mod_at_position`, `block_at_position`, `log`, and `log_executed`.

## Control flow

Tests build a `TestDB` from fixtures through `WithFixture` implementations outside this file. `module_at_position` first finds the file module, then finds the innermost syntactic module and optionally descends into block def maps by locating the containing function and block expression scopes. Event logging temporarily enables an event vector, runs a closure, and extracts `WillExecute` query debug names for incremental tests.

## Dependencies

The file depends on `base_db`, `salsa`, `hir_expand::FilePosition`, syntax AST traversal, `DefDatabase`, expression bodies/scopes, nameres def-map queries, module sources, and `HasSource` lookups.

## Integration points

`TestDB` is the shared testing substrate for the nameres tests in this work item. Incremental tests depend on its event logging. Scope/location tests depend on module/block discovery. Fixture-backed def-map tests depend on the source database and crate graph setup.

## Risks

The module-position logic compares VFS file IDs instead of editioned file IDs to work around fixture timing; changing file ID handling can break these assumptions. Block detection searches function declarations and syntax ancestors, so non-function bodies or module-in-block edge cases may require more handling. Event logging relies on Salsa debug names and can be fragile across query refactors.

## Test/build signals

All `hir-def` tests using `TestDB` are signals. The most direct coverage in this subset is `nameres/tests/incremental.rs`, which uses `log_executed`, and tests that use fixture positions or module lookups.
