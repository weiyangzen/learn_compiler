# Research: sources/rust/src/bootstrap/configure.py

## Purpose
This script is a compatibility configure shim that translates GNU-style `./configure` options into a generated `bootstrap.toml` and `Makefile`.

## Important APIs/Data Structures
The `Option` class describes configure options. Helper functions `o` and `v` register boolean and value options. Important functions include `parse_args`, `apply_args`, `set`, `parse_example_config`, `to_toml`, `configure_section`, `configure_file`, `write_uncommented`, `write_config_toml`, and `quit_if_file_exists`.

## Control Flow
At import time it registers a large list of supported options and handles `--help`. `parse_args` classifies known, unknown, and missing-value arguments, applies option-checking rules, builds a nested config map, then uses `bootstrap.example.toml` as a commented template. The script's main path refuses to overwrite an existing `bootstrap.toml`, writes `bootstrap.toml`, and writes a configured `Makefile` from `src/bootstrap/mk/Makefile.in`.

## Dependencies
It uses `shlex`, `sys`, `os`, `re`, and the local `bootstrap` module. It depends on `bootstrap.example.toml` and `mk/Makefile.in` existing in the Rust source tree.

## Integration Points
It maps legacy configure flags into bootstrap config keys, including target-specific keys and special handling for local Rust, LLVM paths, full tools, tool lists, codegen backends, host/target lists, and compression formats. Generated config is consumed by `bootstrap.py` and the Rust bootstrap binary.

## Risks
The script edits a template by matching commented keys, so new options must exist in the example config or generation fails. Last-value-wins semantics can surprise users unless option checking catches duplicates. TOML serialization is custom and limited.

## Test/Build Signals
`bootstrap_test.py` covers unknown options, missing values, option-checking behavior, known option parsing, and generated TOML parsing. Operational signals are successful `./configure` runs and usable generated `bootstrap.toml`/`Makefile`.
