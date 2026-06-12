# Research: sources/rust/src/bootstrap/src/core/build_steps/setup/tests.rs

## Purpose
This file tests that editor setup template hashes in `setup/hashes.json` match the actual embedded editor settings templates. It protects `x.py setup editor` from stale hash metadata.

## Important APIs/Data Structures
- `check_matching_settings_hash` is the sole test.
- It iterates over `EditorKind::ALL`.
- `BTreeMap` stores mismatches deterministically.
- `sha2::Sha256` and `hex_encode` compute template hashes.
- `INSTA_UPDATE` controls whether the test rewrites the JSON hash file.

## Control Flow
The test hashes each editor's `settings_template`, compares it with the last recorded hash from `editor.hashes()`, and returns if there are no mismatches. If mismatches exist and `INSTA_UPDATE` is set to a non-zero value, it clones `PARSED_HASHES`, replaces the latest hash for each mismatched editor with the actual hash, and writes pretty JSON plus a trailing newline to `src/core/build_steps/setup/hashes.json`. Otherwise it prints mismatch details and panics.

## Dependencies
The test depends on private setup module APIs made visible through the test module: `EditorKind::ALL`, `settings_template`, `hashes`, and `PARSED_HASHES`. It also depends on `CARGO_MANIFEST_DIR` pointing at the bootstrap crate root.

## Integration Points
It is tied directly to `setup.rs` and `setup/hashes.json`. The blessed update path is intended to be run through bootstrap's test blessing workflow, and the error message points users toward `x test --bless -- hash`.

## Risks
Because the update path rewrites the JSON file, running tests with `INSTA_UPDATE` can intentionally modify the source tree. The test only checks the latest hash per editor; it does not validate historical entries except by preserving them during rewrite. If `EditorKind::ALL` misses an editor, that editor's hashes will not be checked.

## Test/Build Signals
The direct signal is this unit test passing or panicking. On failure it reports `recorded hash did not match actual hash` with expected and actual SHA-256 values for each mismatched editor.
