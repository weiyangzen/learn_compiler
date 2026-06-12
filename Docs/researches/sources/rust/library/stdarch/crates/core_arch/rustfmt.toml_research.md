# Research: sources/rust/library/stdarch/crates/core_arch/rustfmt.toml

## Purpose
This is an empty rustfmt configuration file for the `core_arch` crate.

## Important APIs/Data Structures
No rustfmt options are defined. The file's presence can still mark a crate-local formatting configuration boundary.

## Control Flow
There is no executable control flow.

## Dependencies
Formatting behavior falls back to rustfmt defaults or parent/workspace configuration, because this file defines no keys.

## Integration Points
`ci/style.sh` runs `cargo fmt --all -- --check`; rustfmt may discover this file while formatting `core_arch`. Because it is empty, it should not change formatting relative to defaults.

## Risks
The main risk is confusion: maintainers may expect crate-specific formatting, but no settings exist. Future additions to this file would affect formatting for a broad intrinsic codebase.

## Test/Build Signals
The style job indirectly validates that an empty rustfmt file is accepted by rustfmt. There is no Rust build signal tied to this file.
