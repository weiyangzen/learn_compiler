# Research: sources/rust/src/tools/rust-installer/src/lib.rs

## Purpose

Defines the library module graph for `rust-installer` and re-exports the actor types used by the CLI.

## Important APIs and Data Structures

The file imports the `util` macro module, declares `combiner`, `compression`, `generator`, `scripter`, and `tarballer`, re-exports `Combiner`, `Generator`, `Scripter`, and `Tarballer`, and defines `RUST_INSTALLER_VERSION: u32 = 3`.

## Control Flow

Compilation expands the utility macro definitions first, then builds the implementation modules. CLI code imports the re-exported actor types through the `installer` crate name.

## Dependencies

Depends on local modules only. The version constant must remain in sync with installer metadata expected by generated packages and combined installers.

## Integration Points

Integrated by `src/main.rs` subcommands and by generated installer metadata in `generator.rs` and `combiner.rs`. The version is validated when combining tarballs.

## Risks

Risks include version skew with external expectations or generated package contents, and breaking the CLI if re-exports are renamed.

## Test and Build Signals

Signals are successful compilation of the `rust-installer` binary and combine tests that reject mismatched installer versions.
