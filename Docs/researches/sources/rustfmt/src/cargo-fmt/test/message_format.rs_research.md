# Research: sources/rustfmt/src/cargo-fmt/test/message_format.rs

## Purpose
Tests conversion from `cargo fmt --message-format` values into rustfmt arguments and errors.

## Important APIs/data structures
Uses `convert_message_format_to_rustfmt_args` from the parent module and conditional macros `nightly_only_test` and `stable_only_test`.

## Control flow
Tests validate invalid format errors on nightly/stable, JSON conflicts with `--check` or existing `--emit`, stable rejection of JSON, JSON success on nightly, human no-op behavior, and short format adding or preserving file-list flags.

## Dependencies
Depends on cargo-fmt internals and `rustfmt_config_proc_macro` conditional test attributes.

## Integration points
Guards the user-facing `--message-format` option implemented in `cargo-fmt/main.rs`.

## Risks
Because nightly/stable tests are conditionally compiled, channel misconfiguration can skip expected coverage. The JSON success test is a direct signal for accidental duplicate argument insertion.

## Test/build signals
Passing tests confirm `short`, `human`, and `json` conversion semantics for the active release channel.
