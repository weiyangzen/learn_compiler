# Research: sources/rust/src/tools/rust-installer/src/tarballer.rs

## Purpose

Implements deterministic tarball creation for installer packages and raw input directories.

## Important APIs and Data Structures

The `Tarballer` actor exposes input name, output prefix, work directory, compression profile/formats, and override mtime. Important helpers are `append_path` and `get_recursive_paths`.

## Control Flow

`run` exits early for the `NoOp` profile, creates a combined encoder for selected formats, collects directories and files under the work/input path, sorts directories and reverse-byte-sorts files, appends directories first, then files or symlinks with deterministic headers and override mtime, and finishes all encoders.

## Dependencies

Depends on `tar`, `walkdir`, `rayon`, filesystem metadata APIs, and compression types from `compression.rs`. Windows receives executable-bit repair for common executable/script extensions.

## Integration Points

Integrated by `Generator`, `Combiner`, and `make-tarballs.sh`. Archive reproducibility and installability depend on this module's ordering, modes, and mtime handling.

## Risks

Risks include path validation edge cases for absolute inputs, symlink behavior across platforms, Windows executable-mode heuristics, and partially completed compressed outputs on write failure.

## Test and Build Signals

Signals are compression-format tarball tests in `test.sh`, archive inspection for deterministic mtimes/modes, and successful extraction/installation of generated packages.
