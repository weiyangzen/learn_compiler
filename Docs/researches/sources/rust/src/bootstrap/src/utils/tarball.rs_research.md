# Research: sources/rust/src/bootstrap/src/utils/tarball.rs

## Purpose

This module owns bootstrap distribution tarball assembly. It prepares image and overlay directories, adds component payloads and legal files, invokes the rust-installer tool in generate/combine/bare modes, and returns paths for the compressed and decompressed artifacts.

## Important APIs and Data Structures

Key types are `OverlayKind`, `Tarball<'a>`, and `GeneratedTarball`. `OverlayKind::legal_and_readme` and `OverlayKind::version` select component metadata. `Tarball::new`, `new_targetless`, `add_file`, `add_renamed_file`, `add_dir`, `add_bulk_dir`, `generate`, `combine`, and `bare` are the builder-facing API. `non_bare_args` centralizes rust-installer manifest, package, overlay, and output arguments.

## Control Flow

Construction removes any previous temporary tarball directory, records image/overlay locations, and accumulates payload additions into `image`. Generation computes the component/package name, writes version and commit metadata into the overlay, copies any bootstrap config, adds legal/readme files, builds a `BootstrapCommand` for rust-installer, chooses compression settings, optionally pins archive file mtimes to the last git commit timestamp, runs the tool, checks for symlinks unless permitted, and returns `GeneratedTarball` paths.

## Dependencies

It depends on bootstrap `Builder`, `Kind`, dist package naming, `FileType`, `BootstrapCommand`, `move_file`, `t`, channel metadata writers, rust-installer, walkdir, filesystem operations, configured compression settings, and git metadata from `builder.rust_info()`.

## Integration Points

Distribution build steps use this module to produce rustc, cargo, clippy, miri, rustfmt, rust-analyzer, LLVM, GCC, codegen, Enzyme, and related install artifacts. The returned `GeneratedTarball` is consumed by combine/install/dist steps and by callers that need the decompressed output for validation or packaging.

## Risks

Packaging changes can silently alter release artifact layout, component manifests, reproducibility, legal file inclusion, or rustup compatibility. The symlink check is important for Windows and rustup-toolchain-install-master. Compression profile handling deliberately forbids `no-op` outside `x install`, so config changes can panic in dist builds.

## Test and Build Signals

Strong signals are successful `x.py dist`/`x.py install`, rust-installer invocation success, expected tarball names under `distdir`, no symlink panic, stable archive mtimes for the same git commit, and component manifests that include the right overlay metadata and legal files.
