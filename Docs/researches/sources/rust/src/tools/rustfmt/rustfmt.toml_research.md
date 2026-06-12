# Research: sources/rust/src/tools/rustfmt/rustfmt.toml

## Purpose
This configuration file defines rustfmt's formatting policy for formatting the rustfmt source tree itself.

## Important APIs/Data Structures
The file sets `error_on_line_overflow = true`, `error_on_unformatted = true`, `style_edition = "2024"`, and `overflow_delimited_expr = false`.

## Control Flow
Rustfmt loads this file through its normal config discovery when formatting files under the tool directory. CLI options can override values depending on precedence rules.

## Dependencies
The file depends on rustfmt config parsing and the availability of the specified style edition and options.

## Integration Points
It is consumed by rustfmt runs from developer workflows, bootstrap formatting, and possibly CI formatting checks. The `check_diff` file finder can also read rustfmt ignore lists from rustfmt config files, though this file contains no ignore list.

## Risks
Strict overflow/unformatted settings make formatting failures more visible but can also turn edge cases into hard failures. Style-edition changes can create broad diffs across the codebase.

## Test/Build Signals
Running rustfmt over the crate with this config should succeed without line-overflow or unformatted-code errors. CI test suites indirectly rely on the config being parseable.
