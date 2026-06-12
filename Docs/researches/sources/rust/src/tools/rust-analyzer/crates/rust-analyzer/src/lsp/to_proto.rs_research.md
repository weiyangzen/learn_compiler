# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/lsp/to_proto.rs

## Purpose

`to_proto.rs` is rust-analyzer's outbound LSP conversion layer. It translates internal IDE, analysis, source-change, navigation, runnable, diagnostic-adjacent, semantic-token, inlay-hint, code-action, test, and command data into `lsp_types` or `lsp_ext` payloads that handlers can send to the language client.

The file centralizes policy about client capability differences: UTF-8 versus wide position encodings, line ending normalization, label-details support, insert/replace completion edits, semantic-token fallback, location-link support, workspace edit annotations, snippet edits, lazy completion/inlay resolution, and runnable command shapes.

## Important APIs/Data Structures

- `position` and `range` convert `TextSize`/`TextRange` through `LineIndex`, respecting `PositionEncoding::Utf8` or wide encodings.
- Symbol and diagnostic mapping functions include `symbol_kind`, `structure_node_kind`, `completion_item_kind`, `document_highlight_kind`, and `diagnostic_severity`.
- Edit conversion is split between plain `text_edit`, completion-specific `completion_text_edit`, snippet-aware `snippet_text_edit`, `snippet_text_document_edit`, `snippet_text_document_ops`, `snippet_workspace_edit`, and `workspace_edit`.
- `completion_items` and private `completion_item` transform `ide::CompletionItem` into LSP completion items, including relevance sort text, preselect, deprecated tags, lazy resolve data, imports-on-the-fly data, ref completions, snippets, and additional edits.
- `signature_help`, `inlay_hint`, and private `inlay_hint_label` convert call info and lazy inlay hint properties into LSP structures.
- `semantic_tokens`, `semantic_token_delta`, and private `semantic_token_type_and_modifiers` map IDE highlight tags/modifiers into rust-analyzer's semantic token registry and standard fallback mode.
- Navigation helpers include `url`, `url_from_abs_path`, `optional_versioned_text_document_identifier`, `location`, `location_from_nav`, `location_link`, `location_info`, and `goto_definition_response`.
- `runnable`, `code_lens`, `test_item`, `code_action`, and `call_hierarchy_item` bridge IDE objects to rust-analyzer LSP extensions.
- The nested `command` module builds client-side command envelopes such as `rust-analyzer.runSingle`, `debugSingle`, `showReferences`, `gotoLocation`, `triggerParameterHints`, and `rename`.

## Control Flow

The common flow is handler -> analysis result -> `to_proto` converter -> serializable LSP value. Converters usually take a `GlobalStateSnapshot` when they need file URLs, file versions, config capability flags, target specs, line indexes, or library-file checks.

Completion conversion first filters deprecated items, computes the maximum relevance score, and converts each item. Each item chooses which fields are included eagerly versus deferred into `data` based on `CompletionFieldsToResolve`. It separates the main completion edit from additional edits because LSP completion edits cannot express arbitrary edit sets. If a ref-match variant exists, it emits a second completion item with a reference edit and separate resolve hash.

Workspace edit conversion orders file operations carefully. `snippet_workspace_edit` emits create-file operations before source edits so initial contents can be represented as a following edit, then emits non-create file-system operations. It adds change annotations when supported, including an outside-workspace confirmation annotation for library files. Plain `workspace_edit` asserts that the source change is not snippet-based and downcasts the snippet extension form into standard LSP edits.

Snippet merging is the most complex local flow. `merge_text_and_snippet_edits` walks text edits and snippet placeholder ranges together, maintains an offset mapping from edited text back to original source ranges, inserts tabstops/placeholders into replacement text, escapes snippet meta characters, and emits snippet or plain edits depending on whether an edit intersects placeholders.

Semantic token flow builds a fresh result id from `TOKEN_RESULT_COUNTER`, filters syntax-only tokens when semantic tokens augment syntax tokens, maps each highlight to token type/modifier bits, applies standard fallback when required, splits multiline ranges by line, strips trailing newline ranges, and pushes delta-encoded ranges through `SemanticTokensBuilder`.

Runnable and code-lens flow first locates a `TargetSpec` for the runnable's file. Cargo targets become cargo or override shell runnable args; `project.json` targets become configured shell runnables; detached/no-target files get best-effort cargo args from the file's parent directory. Code lens generation then wraps run/debug/update-test/reference commands around those runnables and navigation locations.

## Dependencies

This file depends heavily on `ide` data types (`CompletionItem`, `InlayHint`, `SourceChange`, `NavigationTarget`, `Runnable`, `Assist`, `TestItem`, `Highlight`, `TextEdit`, `SnippetEdit`), `ide_db` support (`format_docs`, `MiniCore`, `ChangeAnnotationId`, `FxHasher`), `lsp_types`, local `lsp_ext`, local semantic-token helpers, `Config`, `GlobalStateSnapshot`, `LineIndex`, and `TargetSpec`/`CargoTargetSpec`.

Serialization for lazy resolve payloads uses `serde_json::to_value`; completion hashes are base64-encoded via `base64`; token diffs and builders come from `crate::lsp::semantic_tokens`; path/URL handling uses `vfs::AbsPath` and `paths` Windows prefix components.

## Integration Points

Request handlers call these functions when returning LSP results for completion, signature help, semantic tokens, folding ranges, navigation, code actions, runnables, code lenses, tests, call hierarchy, hover markup, and rename errors. The main loop indirectly depends on these conversions when publishing diagnostics/test explorer updates or responding to client refreshes.

The file is coupled to client capability configuration. Changes here must stay aligned with capability negotiation in rust-analyzer config/capabilities code and with the custom protocol types in `lsp_ext`.

`TargetSpec` integration is important for `runnable`, `code_lens`, and `test_item`, because LSP-visible run/debug/test commands depend on crate graph and project model metadata.

## Risks

Position conversion bugs can corrupt almost every LSP feature, especially with UTF-16 clients, multibyte text, or DOS line endings. Edit conversion bugs are high impact because clients apply these edits directly to user files.

Completion edit splitting and snippet merging are subtle. Overlapping edits, shifted placeholder ranges, source changes that combine insertions/deletions, and snippet escaping can produce invalid or dangerous workspace edits if the offset logic regresses.

Lazy resolve data hashes and file versions must remain stable enough to validate stale client resolve requests. If eager/deferred field policies drift from client capability support, completions and inlay hints may lose documentation, edits, or tooltips.

`url_from_abs_path` has platform-sensitive Windows drive-letter behavior. Regressions there cause file identity mismatches on Windows only.

Semantic token fallback must match the advertised legend. Adding new highlight kinds without updating fallback/legend logic can make clients miscolor or reject token streams.

## Test/Build Signals

The file has substantial in-file tests around folding range line-fixup, signature help with ignored code, snippet rendering cases, snippet escaping, offset adjustment across edits, DOS line endings, and Windows drive-letter lowercasing.

Useful focused test signals are rust-analyzer crate tests that include `lsp::to_proto::tests::*`, especially `snippet_rendering_*`, `conv_fold_line_folding_only_fixup`, and `test_lowercase_drive_letter`. Broader build signals are `cargo test -p rust-analyzer` and integration tests exercising completion, code action, inlay hint, semantic token, runnable, and code lens handlers.
