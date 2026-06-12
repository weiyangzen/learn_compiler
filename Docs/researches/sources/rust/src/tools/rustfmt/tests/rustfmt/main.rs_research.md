# Research: sources/rust/src/tools/rustfmt/tests/rustfmt/main.rs

## Purpose
Integration tests for the `rustfmt` command-line binary, covering config printing, inline configs, help text, module-resolution diagnostics, overflow errors, invalid config errors, generated files, and check-mode behavior.

## Important APIs/Data Structures
Uses `rustfmt_with_extra`, `rustfmt`, `assert_that!`, `TempFile`-style file handling through standard library APIs, and many `#[test]` functions that invoke the built `RUSTFMT` binary.

## Control Flow
The harness launches rustfmt with argument sets and optional stdin, captures stdout/stderr, and checks exact or partial diagnostic text. Several tests run against parser/module/config fixtures to validate CLI-facing error behavior.

## Dependencies
Depends on `RUSTFMT` environment variable, standard process/filesystem APIs, rustfmt config proc macros, and fixture files under `tests`.

## Integration Points
This file checks the public CLI contract on top of the formatter library. It complements in-crate tests by validating process behavior, emitted diagnostics, and user-visible command options.

## Risks
Exact diagnostic strings and platform paths are brittle. Tests that remove or create files must avoid leaking state, and generated-file/config fixtures must remain aligned with rustfmt behavior.

## Test/Build Signals
Signals are process exit status expectations plus stdout/stderr assertions. A failing test usually marks a user-visible CLI regression.
