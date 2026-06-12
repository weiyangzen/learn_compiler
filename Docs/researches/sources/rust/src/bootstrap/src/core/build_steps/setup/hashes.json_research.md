# Research: sources/rust/src/bootstrap/src/core/build_steps/setup/hashes.json

## Purpose
This JSON file stores historical SHA-256 hashes for editor settings templates used by `x.py setup editor`. It lets setup distinguish current generated settings, older generated settings that can be replaced, and user-modified settings that should be backed up before replacement.

## Important APIs/Data Structures
The file is a JSON object keyed by lowercase editor names: `emacs`, `helix`, `vim`, `vscode`, and `zed`. Each value is an ordered list of hex SHA-256 hashes. The latest hash is the last element, and earlier elements represent previous generated templates.

## Control Flow
The file has no executable control flow. At runtime `setup.rs` includes it with `include_str!("setup/hashes.json")`, deserializes it into a `BTreeMap<EditorKind, Vec<&'static str>>`, and uses the last hash as the current template identity. Existing settings whose hash matches the last entry are skipped; hashes matching earlier entries are treated as outdated generated files; all other hashes are treated as user modifications.

## Dependencies
It depends on the editor templates embedded in `setup.rs`: Emacs Eglot, Helix, shared Vim/VS Code rust-analyzer settings, and Zed settings. It also depends on `EditorKind` serde names and SHA-256 hex encoding staying consistent.

## Integration Points
`create_editor_settings_maybe` reads these hashes through `EditorKind::hashes`. `setup/tests.rs` compares the latest hash for each editor against the actual template contents and can rewrite this file when `INSTA_UPDATE` is enabled.

## Risks
If a template changes without appending or updating the latest hash, setup will misclassify freshly generated settings as modified or stale. If historical hashes are removed, setup may stop recognizing older generated files and unnecessarily back them up as user changes. Vim and VS Code intentionally share the same settings template, and `setup.rs` reinforces that mapping, so those lists should stay compatible.

## Test/Build Signals
The primary signal is the `check_matching_settings_hash` unit test in `setup/tests.rs`. A mismatch prints the expected and actual hashes and suggests running the blessed update path or manually updating this JSON file.
