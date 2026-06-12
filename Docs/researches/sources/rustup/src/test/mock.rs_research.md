# Research: sources/rustup/src/test/mock.rs

## Purpose

This file defines an in-memory builder for mock rust-installer payloads. It creates the directory layout expected by rustup's installer code, including component directories, `manifest.in` files, `components`, payload files, executable mock binaries, and `rust-installer-version`.

## Important APIs/Data Structures

- `MockInstallerBuilder` contains a list of `MockComponentBuilder` values and has constructors for standard library, cross standard library, rustc, cargo, RLS, docs, analysis, source, and combined installers.
- `MockComponentBuilder` names one rust-installer component and lists its files.
- `MockFile` represents either a single file or a directory tree. It supports `new`, `new_arc`, `new_dir`, `executable`, and `build`.
- `Contents` distinguishes file payloads from directory payloads.
- `MockContents` stores shared bytes plus executable permission state.

## Control Flow

Tests or the mock distribution builder choose component constructors on `MockInstallerBuilder`. `build` appends component names to the installer's `components` file, creates a component directory, writes each file path into that component's `manifest.in` as `file:` or `dir:`, materializes the files, and finally writes `rust-installer-version` with version `3`.

`MockFile::build` joins its relative path onto the target component directory. File contents are written by `MockContents::build`, which creates parent directories and sets Unix executable bits when requested.

## Dependencies

The file depends on `clitools::mock_bin` for reusable mock executables, host tuple helpers for target-specific component names, and `topical_doc_data::unique_paths` for realistic doc paths. It uses only standard filesystem APIs otherwise.

## Integration Points

`dist.rs` converts these builders into archive packages for mock distribution servers. `clitools.rs` also uses `mock_bin` and `MockFile` to create custom toolchains for `--link-local` and `--copy-local` tests. The generated layouts feed rustup's real `rust-installer` handling.

## Risks

The mock layout must stay aligned with rust-installer expectations; incorrect `manifest.in` prefixes, component names, or version files can make tests fail for reasons unrelated to production code. Unix executable bit handling is conditional, so executable behavior on Windows relies on file suffix and process spawning rather than permissions. Shared `Arc<Vec<u8>>` payloads are efficient but require path/version sidecar files to distinguish mock binaries.

## Test/Build Signals

Signals include successful archive creation in `dist.rs`, component installation/removal tests, and CLI tests where `rustc`, `cargo`, or `rls` run `--version`. Missing `components`, bad manifests, or non-executable mock bins generally appear as install failures or proxy command failures.
