# Research: sources/rust/src/tools/jsondocck/src/config.rs

## Purpose

Parses command-line options for `jsondocck`.

## Important APIs/Data Structures

`Config` stores `doc_dir` and `template`. `parse_config` defines required `--doc-dir` and `--template` options plus help.

## Control Flow

The parser prints usage and exits when no arguments or help are provided, otherwise it unwraps getopts parsing and required options.

## Dependencies

Depends on `getopts` and process exit behavior.

## Integration Points

Feeds `main.rs` with the documentation output directory and template file path used by `Cache` and directive discovery.

## Risks

Malformed options panic through `unwrap` rather than returning structured errors. Usage text mentions positional names even though options are required.

## Test/Build Signals

Signals include help/usage output, missing required option errors from getopts, and successful `Config` construction.
