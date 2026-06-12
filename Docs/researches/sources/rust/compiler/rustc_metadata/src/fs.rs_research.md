# Research: sources/rust/compiler/rustc_metadata/src/fs.rs

## Purpose

This module writes encoded crate metadata to temporary files, moves or streams metadata outputs, and loads the resulting metadata back into `EncodedMetadata` for later embedding.

## Important APIs/data structures

`METADATA_FILENAME` is `lib.rmeta`. `emit_wrapper_file` writes metadata bytes into a named file under a temporary directory. `encode_and_write_metadata` drives metadata output creation. `non_durable_rename` abstracts platform-specific rename behavior. `copy_to_stdout` streams metadata to stdout.

## Control flow

`encode_and_write_metadata` computes the final metadata output name, creates a temp directory in the output directory, selects full and optional stub metadata paths, and calls `encode_metadata` when needed. If metadata output was requested, it renames the temp file to the final output or copies it to stdout. It emits artifact notifications when configured, then creates `EncodedMetadata` from the full/stub paths and temp-dir lifetime.

Linux `non_durable_rename` removes the destination before rename to avoid filesystem writeback heuristics; other platforms call `std::fs::rename`.

## Dependencies

The module depends on `TyCtxt`, `Session`, output filename/type helpers, `TempDirBuilder`, `MaybeTempDir`, `EncodedMetadata`, `encode_metadata`, and file-output diagnostics from `errors.rs`.

## Integration points

Metadata produced here is consumed by codegen for embedding into rlibs/dylibs and by `--emit metadata`. The temporary-file strategy protects crate search from observing partially written `.rmeta` files.

## Risks

Output-to-stdout must reject TTY binary output. Temp files must be on the same filesystem as the final output for rename to work. Empty metadata files are intentionally created when metadata is not needed, simplifying output handling but requiring readers to tolerate empty rmeta in some contexts.

## Test/build signals

`--emit metadata`, `--emit metadata=-`, save-temps, embedded metadata, proc-macro metadata, and concurrent build scenarios are relevant tests. `cargo check -p rustc_metadata` catches API changes.
