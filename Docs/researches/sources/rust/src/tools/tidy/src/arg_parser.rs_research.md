# Research: sources/rust/src/tools/tidy/src/arg_parser.rs

## Purpose

This module defines tidy's CLI parser using Clap and materializes command-line values into a `TidyArgParser` struct used by the main tidy binary.

## Important APIs and Data Structures

Important APIs are `TidyArgParser`, `TidyArgParser::command`, `build`, and `parse`. Fields include root path, cargo path, output directory, concurrency, npm path, verbosity, bless mode, optional CI override, optional extra checks, and trailing positional args.

## Control Flow

`command` declares required path and concurrency arguments plus boolean or optional flags. `parse` obtains real CLI matches, while `build` extracts typed values, collects comma-delimited `--extra-checks`, and gathers trailing args after `--`.

## Dependencies

Dependencies are `clap::{Command, Arg, ArgAction, ArgMatches, value_parser}`, `PathBuf`, and `NonZeroUsize` for concurrency validation.

## Integration Points

It integrates the external `rust-tidy` invocation with internal modules that need root/output/cargo/npm paths and extra-check options.

## Risks

Risks include very long chained Clap builder lines that are easy to alter incorrectly, required-argument mismatches with build-system invocation, and trailing positional parsing depending on `.last(true)` semantics.

## Test and Build Signals

Signals are parser unit tests in `arg_parser/tests.rs` and smoke invocations of `rust-tidy --help` or full required-argument parsing.
