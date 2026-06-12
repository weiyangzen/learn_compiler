# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/cli/lsif.rs

## Purpose
This file implements the `lsif` CLI command, generating Language Server Index Format JSON lines from rust-analyzer's static index.

## Important APIs/Data Structures
`LsifManager` owns LSIF ID allocation and maps token, range, file, and package identities to LSIF vertices. `Id` wraps numeric LSIF IDs. Key methods include `add_vertex`, `add_edge`, `get_token_id`, `get_package_id`, `get_range_id`, `get_file_id`, `add_file`, and `add_token`. `flags::Lsif::run` loads the workspace and drives index emission.

## Control Flow
The command discovers a project manifest, loads a workspace, runs build scripts, loads rust-analyzer's database, computes a `StaticIndex`, emits LSIF metadata, emits file/document/range/folding entries for each indexed file, then emits hover, moniker, definition, and reference edges for each token.

## Dependencies
It depends on `ide::StaticIndex` and related token/moniker types, `lsp_types::lsif`, `load_cargo`, `project_model`, VFS, line-index conversion, and rust-analyzer LSP conversion helpers.

## Integration Points
This exporter bridges rust-analyzer semantic indexing to LSIF consumers. It uses UTF-16 LSP ranges and package metadata from rust-analyzer monikers, and it can include or exclude vendored libraries.

## Risks
Several paths use `unwrap()` for file paths, URLs, serialization, and range maps; malformed virtual paths or missing references can panic. LSIF output ordering and ID assignment are stateful, so changes to static index traversal can alter downstream diffs. The command always runs build scripts.

## Test/Build Signals
There are no local tests in the file. Operational signals are stderr timing messages and the emitted LSIF JSON lines written to the provided output writer.
