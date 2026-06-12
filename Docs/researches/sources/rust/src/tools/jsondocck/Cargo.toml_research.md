# Research: sources/rust/src/tools/jsondocck/Cargo.toml

## Purpose

Declares the `jsondocck` tool for checking rustdoc JSON output against source-file directives.

## Important APIs/Data Structures

The manifest sets edition 2021 and depends on `jsonpath-rust`, `getopts`, `regex`, `shlex`, `serde_json`, and `fs-err`.

## Control Flow

Cargo builds modules for config parsing, directive parsing/checking, cache management, and error reporting.

## Dependencies

Depends on JSONPath evaluation, shell-like directive splitting, and filesystem wrappers.

## Integration Points

Used by rustdoc JSON tests where `//@` directives in template files assert properties of generated JSON.

## Risks

Dependency behavior, especially JSONPath syntax handling and shlex parsing, directly affects accepted directive syntax.

## Test/Build Signals

Build signals are cargo compilation; runtime signals are directive pass/fail output with line numbers.
