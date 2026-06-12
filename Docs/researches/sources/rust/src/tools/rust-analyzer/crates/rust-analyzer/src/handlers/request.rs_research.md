# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/handlers/request.rs

## Purpose

`request.rs` implements rust-analyzer's LSP request handlers. It translates LSP request parameters into IDE analysis calls, converts analysis results back into LSP or rust-analyzer extension responses, and handles stateful requests such as workspace reload, test execution, completion/code-action resolve, semantic-token delta caching, and formatting.

## Important APIs and Data Structures

- Workspace/admin handlers include `handle_workspace_reload`, `handle_proc_macros_rebuild`, `handle_analyzer_status`, `handle_memory_usage`, debug view handlers, dependency fetching, internal config fetching, and failed-obligation inspection.
- Editing and navigation handlers include selection range, matching brace, join lines, on-enter, on-type formatting, diagnostics, document/workspace symbols, will-rename, goto definition/declaration/implementation/type, parent/child modules, hover, rename, references, formatting, code actions, code lenses, highlights, SSR, inlay hints, call hierarchy, semantic tokens, external docs, open Cargo.toml, and move item.
- Test and runnable handlers include `all_test_targets`, `find_test_target`, `handle_run_test`, `handle_discover_test`, `handle_runnables`, and `handle_related_tests`.
- Key data types are `GlobalState`, `GlobalStateSnapshot`, `FilePosition`, `FileRange`, `SourceChange`, `TextEdit`, `Runnable`, `TargetSpec`, `CargoTargetSpec`, `TestTarget`, `lsp_ext` request/response structs, and `lsp_types` protocol structs.
- Internal helpers include `parse_action_id`, hover action link builders, `should_skip_for_offset`, `should_skip_target`, `run_rustfmt`, `crate_path`, `to_url`, `resource_ops_supported`, `resolve_resource_op`, and `diff`.

## Control Flow

Most handlers follow the same pattern: convert URI/range/position with `from_proto`, get the file line index from the snapshot, call a `snap.analysis` method with config derived from `snap.config`, then convert the result with `to_proto`. `try_default!` turns excluded or missing files into default responses, preserving LSP request success for files outside analysis.

Workspace reload clears proc-macro clients and queues workspace or build-data reloads. Analyzer status assembles workspace, analysis, version, and config text. Debug view handlers call direct analysis debug APIs. Test execution terminates any existing run, maps requested namespace IDs to Cargo targets, starts `CargoTestHandle`s, and tracks remaining stdout/stderr completion jobs. Test discovery converts IDE test items into extension `TestItem`s.

Navigation, symbol, hover, code lens, call hierarchy, and reference handlers resolve positions to `FilePosition`, call the relevant analysis query, and convert navigation targets or ranges to LSP locations. Hover additionally prepares command-link groups for references, implementations, run/debug/update-test, and goto-type actions when both hover-action config and client command support allow them.

Completion and inlay-hint resolve requests re-run the original analysis query with forced full-resolution fields, validate versions where available, and identify the matching item by stable hash or hash-like resolve data. Completion resolve also computes import edits and rejects overlapping edits to maintain LSP compliance.

Code actions are produced from assists plus cargo-check fixes. When the client supports resolve, unresolved actions carry `CodeActionData` with original params, version, and action id; resolve validates the file version, reparses the action id, reruns the single assist, verifies identity, and fills edit/command fields. Rename and code-action paths validate requested file resource operations against client capabilities.

Semantic-token handlers compute highlighting with syntactic fallback while proc macros are not loaded, convert highlights to LSP tokens, and cache full-token results by URI. Full-delta removes the cached value, checks `previous_result_id`, returns a token edit if possible, and otherwise returns a full token set while refreshing the cache. Range tokens do not update the cache.

Formatting reads the full file, builds either rustfmt or custom formatter commands, supplies file text on stdin, normalizes formatter output line endings, and returns no edits, whole-file replacement, or a dissimilarity-based `TextEdit` diff. Range formatting is rejected unless the rustfmt range-formatting setting is enabled.

## Dependencies

This file depends heavily on `ide` and `ide_db` analysis APIs, `lsp_types`, `lsp_server::ErrorCode`, `project_model` workspace and target metadata, `vfs` paths/file IDs, `toolchain` command construction, `dissimilar` diffing, `base64` completion hash decoding, `serde_json`, `itertools`, and local modules `diagnostics`, `global_state`, `line_index`, `lsp::{from_proto,to_proto,utils}`, `lsp_ext`, `target_spec`, and `test_runner`.

## Integration Points

The request dispatch layer maps LSP and extension method names to these functions. `request.rs` is the broadest integration point between editor requests, configuration capability checks, analysis queries, VFS identity, Cargo/project metadata, formatter processes, test runner processes, flycheck-derived fixes, semantic-token caching, and rust-analyzer-specific extension schemas defined in `lsp/ext.rs`.

## Risks

Stale resolve data is a recurring hazard for completion, inlay hints, code actions, and code lenses; version checks and stable hashes mitigate but do not eliminate editor races. URI and range conversion clamps some positions, which avoids crashes but can hide client-side stale-position bugs. Resource-operation checks must match client capability negotiation or rename/code-action edits may fail late. Formatter execution depends on current directory, `rustfmt.toml`, custom command paths, rustfmt exit-code conventions, and line-ending preservation. Semantic-token cache removal/reinsertion must stay consistent with close notifications and previous-result IDs. Test target matching uses namespace-root string conventions, so package/target renaming or hyphen-to-underscore behavior is a compatibility risk.

## Test and Build Signals

The file includes `diff_smoke_test` for formatter diff edits. Other behavior is covered indirectly through rust-analyzer LSP tests, assist/completion/inlay/semantic-token tests in downstream crates, and editor integration. Important manual signals are successful `cargo test` for the rust-analyzer crate, correct formatting with rustfmt and custom formatters, code-action/rename clients rejecting unsupported resource operations, semantic-token full/delta refresh behavior, and test explorer run/discover flows.
