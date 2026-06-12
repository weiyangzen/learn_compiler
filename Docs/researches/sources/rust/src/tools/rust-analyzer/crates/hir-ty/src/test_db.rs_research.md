# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/test_db.rs

## Purpose
This file defines `TestDB`, the salsa database used by `hir-ty` tests. It wires source files, crate maps, event logging, and helper methods for locating modules and annotations.

## Important APIs/Data Structures
- `TestDB` stores salsa storage, file storage, crate maps, optional event logs, and a nonce.
- `Default` initializes macro expansion behavior, empty crate graph state, roots, and crate graph builder.
- `SourceDatabase` methods delegate file/source-root operations to `base_db::Files`.
- Helpers include `module_for_file_opt`, `module_for_file`, `extract_annotations`, `log`, and `log_executed`.

## Control Flow
Default setup creates a salsa storage callback that records events when logging is enabled, configures high/medium durability inputs, and installs an empty crate graph. Module lookup scans relevant crates and their crate def maps for a module whose origin file matches the requested file. Annotation extraction walks all crates/modules, reads file text, and collects `//^` annotations.

## Dependencies
It depends on base database traits, crate graph helpers, HIR def maps, expansion file ids, salsa, syntax text ranges, and test utility annotation extraction.

## Integration Points
`tests.rs` and focused test modules use this database to build fixtures, run inference, gather annotations, and inspect incremental query execution.

## Risks
`module_for_file` unwraps and will panic when fixtures are malformed or not part of a crate. Event logging uses debug names for salsa ingredients because richer descriptors are unavailable. Shared `Arc<Mutex<Option<Vec<Event>>>>` logging state can be overwritten by nested logging.

## Test/Build Signals
This file is itself test infrastructure. It is validated every time hir-ty fixture tests create a database, mutate file text, or inspect query execution.
