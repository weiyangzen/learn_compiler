# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/config/patch_old_style.rs

## Purpose

This file preserves compatibility with older rust-analyzer configuration layouts. Before the main config deserializer reads client JSON, `patch_json_for_outdated_configs` rewrites known legacy keys into the newer nested key structure used by `config.rs`.

It handles structural migrations that cannot be represented by simple serde aliases, especially moves across namespaces and shape changes such as old completion snippets, call-info settings, feature toggles, and check-on-save migration.

## Important APIs/Data Structures

- `patch_json_for_outdated_configs(json: &mut Value)`: public-to-parent patch function that mutates a JSON configuration object in place.
- `patch!` macro: local mapping helper that copies scalar legacy values from one JSON pointer to another nested object path.
- `merge(dst: &mut Value, src: Value)`: recursive object merge used by all patches; object/object pairs are merged key-by-key, while non-object values overwrite the destination.
- `serde_json::Value` and `json!`: the only data model used by this module.

The legacy-to-current key table includes mappings for assists/imports, cache priming, cargo build-script settings, diagnostics, proc macro attributes, semantic highlighting, hover actions, inlay hints, LRU capacity, runnables, rustc source, and rustfmt range formatting.

## Control Flow

`patch_json_for_outdated_configs` first clones the incoming JSON into `copy`. All decisions are made from the clone while modifications are merged into the original. This prevents earlier patches from influencing later detection.

The `patch!` macro walks each configured source pointer in the clone. If the source is missing or is an object, it skips the patch. If the source exists as a non-object value, it wraps that value in nested objects matching the destination path and merges it into the mutable JSON.

After the table-driven patches, the function applies special migrations:

- `completion.snippets` is moved under `completion.snippets.custom` when the old object is not already just `{ custom: ... }`.
- `callInfo.full` becomes `signatureInfo.documentation.enable` plus `signatureInfo.detail`.
- `cargo.allFeatures` and `checkOnSave.allFeatures` convert to `"all"` feature selectors.
- The pair `completion.addCallArgumentSnippets` and `completion.addCallParenthesis` converts to `completion.callable.snippets`.
- `checkOnSave` object data is copied into `check`, and `checkOnSave.enable` is also rewritten back to the current boolean `checkOnSave` form.

## Dependencies

The file depends only on `serde_json::{Value, json}` and standard-library iterator/map construction through fully qualified names inside the macro. It is a private submodule of `config.rs` and is invoked from `Config::apply_change_with_sink` before `FullConfigInput::from_json`.

## Integration Points

The only direct integration point is the client JSON configuration update path in `config.rs`. Its output must match the underscore-to-pointer naming expected by the `config_data!` accessors and `get_field_json`.

This module also indirectly supports editor extensions and user settings files that still emit old key names. By merging new keys into the same JSON object, it lets current deserialization handle both legacy and current settings together.

## Risks

- The patch table intentionally ignores source values that are objects. This avoids moving whole subtrees incorrectly, but it means some old object-shaped values require explicit special-case handling.
- `merge` overwrites non-object leaves. If a user supplies both old and new keys, the legacy patch can replace current values depending on merge order and destination shape.
- The clone-based design makes patch detection stable, but it also means special patches cannot observe values introduced by earlier table patches.
- Check-on-save migration is shape-sensitive because `checkOnSave` is currently a boolean while old nested check settings move to `check`.
- Compatibility can regress when new structural migrations are added only as serde aliases in `config.rs`; any migration that changes nesting or value shape likely belongs here.

## Test/Build Signals

The module has two focused tests:

- `check_on_save_patching` verifies that a `checkOnSave` object is copied to `check`.
- `check_on_save_patching_enable` verifies that `checkOnSave.enable` becomes the boolean `checkOnSave` while the full object still migrates to `check`.

Additional confidence comes from the config deserialization path in `config.rs`; any added migration should be tested with representative old JSON and the expected patched shape.
