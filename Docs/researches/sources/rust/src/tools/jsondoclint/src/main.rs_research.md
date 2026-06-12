# Research: sources/rust/src/tools/jsondoclint/src/main.rs

## Purpose

Implements the `jsondoclint` CLI for loading a rustdoc JSON file, validating it, and reporting human or JSON-formatted errors.

## Important APIs/Data Structures

`Error`, `ErrorKind`, and `JsonOutput` define validator error reporting. `Cli` accepts the JSON path, `--verbose`, and optional `--json-output`.

## Control Flow

The program normalizes the filename by replacing hyphens with underscores, reads and deserializes the file as both `Crate` and raw JSON, asserts `FORMAT_VERSION`, runs `Validator::check_crate`, optionally writes JSON error output, then prints errors and bails on any validation failure.

## Dependencies

Depends on `anyhow`, `clap`, `fs-err`, `rustdoc_json_types`, `serde`, `serde_json`, and local `json_find`/`validator` modules.

## Integration Points

Used in rustdoc JSON CI/test workflows to reject invalid id graphs and malformed schema relationships.

## Risks

Filename normalization must match rustdoc output. The format version is an assertion, not a recoverable error. Error order can depend on hash-set traversal in the validator.

## Test/Build Signals

Signals include nonzero exit with printed missing-id or custom errors, optional JSON output file, and success for valid rustdoc JSON.
