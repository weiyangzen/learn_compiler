# Research: sources/rust/compiler/rustc_incremental/src/persist/file_format.rs

## Purpose

`persist/file_format.rs` defines a common wrapper format for incremental compilation cache files. The wrapper identifies rustc incremental artifacts and rejects files created by an incompatible compiler version before module-specific decoding begins.

The compatibility policy is conservative: the header includes a magic value, header format version, and compiler version string, normally including the compiler git commit hash.

## Important APIs/data structures

- `FILE_MAGIC` is `RSIC`, the incremental cache magic.
- `HEADER_FORMAT_VERSION` is the header format version.
- `write_file_header(stream, sess)` writes the common header.
- `save_in(sess, path_buf, name, encode)` removes any old file, creates a new `FileEncoder`, writes the header, delegates payload encoding, records artifact size, and emits fatal diagnostics on write failures.
- `OpenFile` contains a read-only mmap and the byte offset where payload data starts.
- `OpenFileError` distinguishes routine cache misses/header mismatches from unexpected I/O errors.
- `open_incremental_file(sess, path)` opens, mmaps, validates the header, and returns `OpenFile`.
- `rustc_version(sess)` computes the version string, with a nightly-only `RUSTC_FORCE_RUSTC_VERSION` override for tests.

## Control flow

Save flow starts with `save_in`: delete the old cache file to avoid mutating hard-linked data, create a new encoder, write the shared header, call the provided encoder closure, and report artifact size.

Load flow opens the file, maps it into memory, reads and validates the magic bytes, reads and validates the header format version, reads the rustc version length and bytes, compares them to the current session version, and returns the mmap plus the post-header position. File-not-found and header mismatches produce `NotFoundOrHeaderMismatch`, allowing callers to ignore stale caches without warnings.

`report_format_mismatch` emits `incremental_info` debug output to stderr only when requested.

## Dependencies

The module uses `rustc_serialize::opaque::FileEncoder`, `rustc_data_structures::memmap::Mmap`, `rustc_session::Session`, tracing, standard filesystem and I/O APIs, and diagnostics from `crate::errors`.

## Integration points

`persist/load.rs` uses `open_incremental_file` to read `dep-graph.bin`, `work-products.bin`, and `query-cache.bin`. Save-side modules use `save_in` to write corresponding payloads. The header protects all of these artifact types with one compatibility check.

Because `OpenFile` exposes `start_pos`, payload decoders can skip the header and read their own format directly from the mmap.

## Risks

The unsafe mmap relies on the current process not modifying or removing the backing file while the map lives. Comments document this for dep graph, work product index, and query cache lifetimes, but other processes cannot be prevented from modifying the file.

The version length is stored as `u8`, so the version string must fit in 255 bytes. Header mismatches are intentionally non-fatal, but unexpected I/O errors are surfaced. Removing old files before writing is important because incremental session setup may use hard links; replacing that behavior with truncation could corrupt shared cache data.

## Test/build signals

Signals include successful cache loading after matching compiler versions, cache invalidation after changing `RUSTC_FORCE_RUSTC_VERSION` in nightly tests, artifact size profiling from `save_in`, and warnings/errors from corrupt payload handling in callers. Build success also validates use of the unstable `file_buffered` feature in the crate.
