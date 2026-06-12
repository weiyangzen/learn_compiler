# Research: sources/rust/src/tools/compiletest/src/runtest/rustdoc_json.rs

## Purpose
This module implements rustdoc JSON tests. It generates rustdoc JSON, validates it against a template using `jsondocck`, and runs `jsondoclint` on the emitted JSON file.

## Important APIs/Data Structures
- `TestCx::run_rustdoc_json_test` is the mode entry point.
- It uses `DocKind::Json` with the shared `document` helper.
- Configured `jsondocck_path` and `jsondoclint_path` are required external tools.

## Control Flow
The runner rejects revisions, recreates the output directory, runs rustdoc in JSON mode, optionally prints rustdoc output when capture is disabled, and fails on rustdoc errors. It then runs `jsondocck --doc-dir <out> --template <test-file>`. If that fails, it reports both checker output and rustdoc output. Finally it locates the generated `<stem>.json` and runs `jsondoclint`.

## Dependencies
The file depends on `std::process::Command`, shared `remove_and_create_dir_all`, `DocKind`, and `TestCx`. The actual JSON generation and validation depend on rustdoc, jsondocck, and jsondoclint.

## Integration Points
It is dispatched by `TestMode::RustdocJson`. The central `document` helper adds `--output-format json -Zunstable-options` and shared rustdoc flags.

## Risks
- Bless mode is explicitly not implemented in this runner.
- Revisions are unsupported.
- The emitted JSON file name is inferred from the test file stem, so rustdoc naming changes would break lint invocation.

## Test/Build Signals
Passing tests require successful rustdoc JSON output, successful template checking, and successful linting of the generated JSON file.
