# Research: sources/rustfmt/src/cargo-fmt/test/mod.rs

## Purpose
Contains top-level tests for `cargo-fmt` command-line option parsing and includes specialized submodules.

## Important APIs/data structures
Imports all parent module items with `use super::*`, declares `message_format` and `targets` test modules, and exercises `Opts` clap parsing.

## Control flow
Tests parse empty, valid, and invalid argument arrays. They verify defaults, grouped and repeated `--package` usage, mandatory `--` separation before rustfmt options, and errors for missing package values.

## Dependencies
Depends on clap parsing generated for `Opts` and parent cargo-fmt types/functions.

## Integration points
Validates the frontend CLI contract before target discovery or rustfmt subprocess execution.

## Risks
These tests focus on parsing and do not execute rustfmt. Raw trailing options depend on clap behavior, so clap upgrades can change expected failures.

## Test/build signals
Passing tests indicate `Opts` accepts supported cargo-fmt forms and rejects malformed package/flag combinations.
