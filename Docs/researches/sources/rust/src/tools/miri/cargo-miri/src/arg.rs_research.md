# Research: sources/rust/src/tools/miri/cargo-miri/src/arg.rs

## Purpose

`arg.rs` provides lightweight command-line flag utilities used throughout cargo-miri phase dispatch and Cargo argument rewriting.

## Important APIs and Data Structures

Important APIs are `has_arg_flag`, `num_arg_flag`, `get_arg_flag_values`, `get_arg_flag_value`, `ArgSplitFlagValue`, and `ArgFlagValueIter`. The key data structure is `ArgSplitFlagValue`, an iterator that yields `Ok(value)` for a named flag's values and `Err(arg)` for all other arguments.

## Control Flow

Flag counting scans `env::args()` until `--`. `ArgSplitFlagValue::next` consumes one argument at a time, stops flag interpretation at `--` while yielding it as a normal argument, handles both `--flag value` and `--flag=value`, and preserves borrowed strings without allocation where possible.

## Dependencies

It depends on `std::env`, `std::borrow::Cow`, and iterator traits. `util.rs` re-exports this module for phase code.

## Integration Points

The file integrates with `phase_cargo_miri` for target/verbosity/help parsing, with `phase_rustc` for rustc argument inspection, and with metadata helper functions that forward selected Cargo flags.

## Risks

The parser is intentionally simple and does not know which unrelated flags take values. Misusing it for flags after `--` or for flags with unusual spelling can produce incorrect forwarding. Owned `name=value` splits allocate because owned strings cannot be borrowed as suffixes.

## Test and Build Signals

Signals are cargo-miri command behavior around repeated flags, `--target`, `--target-dir`, `--emit`, `--crate-name`, and `--`. Focused iterator tests would be valuable even though this crate declares no unit tests.
