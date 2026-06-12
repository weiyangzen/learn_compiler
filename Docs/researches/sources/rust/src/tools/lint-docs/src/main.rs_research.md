# Research: sources/rust/src/tools/lint-docs/src/main.rs

## Purpose

Provides the CLI wrapper for `lint-docs`, parsing bootstrap arguments and invoking `LintExtractor`.

## Important APIs/Data Structures

`doit` parses required flags `--build-rustc-stage`, `--src`, `--out`, `--rustc`, and `--rustc-target`, optional `--rustc-linker`, `-v/--verbose`, and `--validate`.

## Control Flow

Main calls `doit`; on error it prints a contextual help block explaining the tool and exits 1. `doit` validates required options, constructs `LintExtractor`, and calls `extract_lint_docs`.

## Dependencies

Depends on the `lint_docs` library crate, standard argument parsing, paths, and error trait objects.

## Integration Points

Used by bootstrap and tests to run the library extractor with the correct stage compiler and source/output directories.

## Risks

Argument parsing is manual and order-sensitive for values after flags. Missing required values become user-facing errors; unexpected flags abort.

## Test/Build Signals

Signals include explicit missing-flag errors, the explanatory failure footer, and downstream extractor results.
