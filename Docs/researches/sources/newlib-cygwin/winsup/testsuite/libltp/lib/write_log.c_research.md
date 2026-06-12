# Research: sources/newlib-cygwin/winsup/testsuite/libltp/lib/write_log.c

## Purpose
This module records and scans write-history log files. It supports tests that need to reconstruct file write activity and detect corruption by comparing target contents against logged writes.

## Important APIs and Data Structures
- `wlog_open(struct wlog_file *wfile, int trunc, int mode)` opens append and random-access descriptors.
- `wlog_close(struct wlog_file *wfile)` closes both descriptors.
- `wlog_record_write(struct wlog_file *wfile, struct wlog_rec *wrec, long offset)` appends or overlays a packed record and returns the record offset.
- `wlog_scan_backward(struct wlog_file *wfile, int nrecs, int (*func)(struct wlog_rec*, long), long data)` scans records from the end and calls a user callback.
- Internal helpers `wlog_rec_pack` and `wlog_rec_unpack` translate between `struct wlog_rec` and on-disk `struct wlog_rec_disk`.
- `Wlog_Error_String[2048]` stores the last formatted error.

## Control Flow
`wlog_open` temporarily clears umask, opens an append descriptor with optional truncation, then opens a second descriptor for random access. `wlog_record_write` packs fixed and, for appended records, variable-length data. Appended records also get a two-byte length trailer so reverse scanning can find record boundaries; overlays rewrite only the fixed-length prefix at a known offset. `wlog_scan_backward` reads chunks from EOF toward the beginning, preserves incomplete leftovers between chunks, decodes length trailers, aligns records into a scratch buffer, unpacks them, and calls the callback until a requested count or `WLOG_STOP_SCAN`.

## Dependencies
- Standard file APIs: `open`, `close`, `write`, `read`, `lseek`, `umask`.
- `write_log.h` defines `struct wlog_file`, `struct wlog_rec`, `struct wlog_rec_disk`, `WLOG_REC_MAX_SIZE`, and scan constants.
- Platform block size macros choose `BSIZE`.

## Integration Points
File-I/O tests can log pending and completed writes, then scan recent records backward to analyze final file state. The append descriptor preserves record ordering while the random descriptor supports updating asynchronous completion state.

## Risks
- Several `write`, `lseek`, and `close` calls do not check short writes or failures.
- The two-byte record length assumes records remain under 65536 bytes.
- Packing casts offsets, byte counts, and flags to `uint`, which can truncate wider values.
- Error state is global and not thread-safe.
- Reverse scanning is sensitive to malformed or partially written logs.

## Test/Build Signals
- There is no local unit-test block.
- Build relies on `write_log.h` layout matching pack/unpack exactly; comments note both functions must be updated together when the format changes.
