# Research: sources/rust/src/tools/jsondocck/src/cache.rs

## Purpose

Caches the rustdoc JSON file under test and directive variables for `jsondocck` checks.

## Important APIs/Data Structures

`Cache` stores the parsed `serde_json::Value` and a public `HashMap<String, Value>` of variables. `new` derives the JSON filename from the template stem with hyphens replaced by underscores and initializes `FILE`. `select` runs a JSONPath query.

## Control Flow

Construction reads `<doc-dir>/<template-stem>.json`, parses it, and stores it for repeated directive checks. Each directive uses `select` to evaluate a path against the cached JSON.

## Dependencies

Depends on `fs-err`, `serde_json`, `jsonpath-rust`, and `Config`.

## Integration Points

Shared by `Directive::check` to avoid re-reading JSON and to store values captured by `//@ set` directives.

## Risks

File-name normalization must match rustdoc JSON output naming. `select` unwraps JSONPath errors, so bad query syntax panics without line-context despite the FIXME.

## Test/Build Signals

Signals include failure to read/parse the expected JSON file, JSONPath panic on invalid syntax, and variable state in directive errors.
