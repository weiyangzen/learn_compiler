# Research: sources/rust/src/bootstrap/src/core/build_steps/vendor.rs

## Purpose

This file implements the bootstrap vendoring step. It gathers Cargo dependencies for Rust's main workspaces and writes cargo vendor output for the root source tree and for the `library` workspace.

The step is used by `x vendor` and by distribution flows that need vendored dependencies.

## Important APIs and Data Structures

- `VENDOR_DIR` is the fixed directory name `vendor`.
- `default_paths_to_vendor` returns the default manifest paths and required submodules to sync during root vendoring.
- `Vendor` is the `Step` input. It contains extra sync paths, `--versioned-dirs` selection, root directory, optional output directory, and an `only_library_workspace` flag.
- `VendorOutput` contains two cargo-vendor config snippets: `config` for the root vendoring run and `config_library` for the library vendoring run.

Default root workspaces include cargo, clippy test deps, rust-analyzer, Cranelift and GCC codegen backends, library, bootstrap, rustbook, rustc-perf, opt-dist, and the TRPL package used by the book.

## Control Flow

`Vendor::make_run` constructs a default `Vendor` from command-line vendor options in bootstrap config: sync args, versioned dirs, source root, no output override, and full vendoring.

`Vendor::run` starts with a grouped message. If `only_library_workspace` is false, it runs `cargo vendor` from the root directory:

1. Adds `--versioned-dirs` if requested.
2. Computes default paths through `default_paths_to_vendor`.
3. Requires all submodules listed by those defaults.
4. Adds each default manifest as `--sync`.
5. Adds explicitly requested sync paths as additional `--sync`.
6. Sets `RUSTC_BOOTSTRAP=1` and `RUSTC` to the initial rustc.
7. Writes to `<root_dir>/vendor` or `<output_dir>/vendor`.
8. Captures stdout as the root cargo config snippet.

It always performs a second `cargo vendor` from `<root_dir>/library`, also with optional versioned directories and the same bootstrap rustc environment. That output goes to `<root_dir>/library/vendor` or `<output_dir>/library/vendor`, and stdout becomes `config_library`.

## Dependencies

- `core::build_steps::tool::SUBMODULES_FOR_RUSTBOOK` for rustbook submodule requirements.
- `core::builder::{Builder, RunConfig, ShouldRun, Step}` for bootstrap integration.
- `utils::exec::command` for invoking initial cargo.
- `Builder` fields for `src`, `initial_cargo`, `initial_rustc`, config command options, and submodule management.
- Cargo's `vendor` subcommand.

## Integration Points

- Selected by bootstrap's vendor command path through the placeholder alias and default step behavior.
- Used by distribution source packaging to generate vendored dependency directories and cargo config snippets.
- Shares submodule requirements with tool build logic for rustbook and rustc-perf.
- Output paths can be redirected with `output_dir`, allowing vendored trees to be generated outside the source root.
- `only_library_workspace` supports callers that only need library vendoring and should not compute or sync the broader root workspace set.

## Risks

- New Cargo workspaces that need vendoring must be added to `default_paths_to_vendor`; otherwise source tarballs or offline builds can miss dependencies.
- Required submodules must be accurate. Missing submodule declarations can make `x vendor` fail after cargo tries to read unavailable manifests.
- `RUSTC_BOOTSTRAP=1` is required because the library manifest uses unstable `public-dependency`; removing it can break vendoring.
- Output directory handling writes both root and library vendor trees; callers must keep config snippets aligned with where those directories are placed.
- `only_library_workspace` returns an empty root config string by design, which consumers must handle.
- The two vendor runs can produce separate config snippets with different relative paths; mixing them incorrectly can break offline cargo resolution.

## Test and Build Signals

- Successful `cargo vendor` command completion for the root workspace is the main signal when full vendoring is enabled.
- Successful `cargo vendor` command completion in `library/` is always required.
- Captured stdout in `VendorOutput.config` and `VendorOutput.config_library` should contain cargo source replacement configuration, except root config is empty for `only_library_workspace`.
- Submodule availability is validated before the root vendoring command by `require_submodule`.
- `--versioned-dirs` and extra `--sync` arguments are visible in the generated vendor directory naming and dependency set.
