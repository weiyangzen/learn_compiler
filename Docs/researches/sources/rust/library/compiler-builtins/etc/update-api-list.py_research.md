# Research: sources/rust/library/compiler-builtins/etc/update-api-list.py

## Purpose

This Python script regenerates or checks the public libm function list and function-definition mapping from rustdoc JSON and source scanning.

## Important APIs/Data Structures

`Crate` stores `public_functions`, `defs`, and `types`. Key methods are `get_rustdoc_json`, `_init_function_list`, `_init_defs`, `_init_types`, `write_function_list`, and `write_function_defs`. Helpers include `diff_and_exit`, `base_name`, and `ensure_updated_list`.

## Control Flow

The script invokes nightly rustdoc JSON with f16/f128 cfgs, collects public reexported functions from libm module reexports, finds source files defining public functions or related arch/generic implementations, derives type categories from names, then writes `function-list.txt` and `function-definitions.json` or diffs them in `--check` mode.

## Dependencies

Dependencies are Python 3, rustdoc with `-Zunstable-options`, JSON output format, git checkout layout, glob/source text scanning, and the libm source tree.

## Integration Points

It integrates generated data with Rust tidy tests and developer workflows for keeping API coverage lists current.

## Risks

The file contains a FIXME that it needs updates for compiler-builtins sources. Rustdoc JSON schema changes or reexport layout changes can break discovery. `str.rstrip` suffix handling can remove repeated suffix characters rather than exact suffix strings, so type/base inference must be treated carefully.

## Test/Build Signals

Signals are successful script runs and empty diffs from `--check`; stale generated files produce unified diffs.
