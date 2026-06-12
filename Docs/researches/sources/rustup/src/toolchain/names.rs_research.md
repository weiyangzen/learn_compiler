# Research: sources/rustup/src/toolchain/names.rs

## Purpose

This file defines the type system and validation rules for rustup toolchain names. It separates user-entered resolvable names, optional `none` values, resolved official names, custom names, local names, and absolute path-based toolchains so callers can encode where a name came from and whether it still needs host resolution.

## Important APIs/Data Structures

- `InvalidName` enumerates official, custom, path, relative path, missing `bin`, generic, and `+` prefix errors.
- `ResolvableToolchainName` is either a custom name or `PartialToolchainDesc`.
- `MaybeResolvableToolchainName` accepts `none` plus resolvable official/custom names.
- `MaybeOfficialToolchainName` accepts `none` plus official partial descriptions only.
- `ToolchainName` is resolved enough for configuration operations: official `ToolchainDesc` or custom name.
- `ResolvableLocalToolchainName` accepts resolvable names or absolute path toolchains for `RUSTUP_TOOLCHAIN`.
- `LocalToolchainName` represents an actually referable local toolchain: named or path-based.
- `CustomToolchainName` rejects official descriptors, `none`, and path separators.
- `PathBasedToolchainName` validates absolute paths with a `bin/` directory.

## Control Flow

All string conversions run through common `validate`, which rejects a leading `+`, trims trailing slashes, and rejects empty names. Each type then applies narrower validation: official-only parsing through `PartialToolchainDesc`, custom parsing through `CustomToolchainName`, resolved official parsing through `ToolchainDesc`, or path parsing through `PathBasedToolchainName`.

Resolution methods convert partial official names into concrete `ToolchainDesc` values using a host `TargetTuple`, while custom and path-based names pass through unchanged. Display impls preserve the normalized user-facing representation.

## Dependencies

The module depends on `PartialToolchainDesc`, `ToolchainDesc`, and `TargetTuple` from the distribution layer, `thiserror` for diagnostics, and standard path/string traits. Its tests use `proptest` and known target tuple lists from the dist target module.

## Integration Points

CLI parsing, config defaults, override databases, `RUSTUP_TOOLCHAIN`, toolchain files, install commands, and `Toolchain::new` use these types to avoid mixing unresolved, resolved, custom, and path-based names. `ToolchainName` and `LocalToolchainName` feed `Cfg::toolchain_path`.

## Risks

Validation order matters: malformed date-like names may become custom names in some contexts but invalid official names in others. Rejecting `+` is important because command-line `+toolchain` syntax strips that prefix before parsing. Path-based toolchains require absolute paths and `bin/`, so tests that create paths must materialize that directory. Sorting derives from enum and descriptor ordering; changing variants or descriptor ordering changes displayed toolchain lists.

## Test/Build Signals

The embedded property tests validate parsing of partial descriptors, custom names, and mixed resolvable names. `test_toolchain_sort` fixes ordering across official and custom names. Integration signals include diagnostics for invalid toolchain names, `default none`, path toolchain files, and custom toolchain update/default behavior.
