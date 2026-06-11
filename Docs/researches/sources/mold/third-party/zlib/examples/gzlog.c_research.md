# Research: sources/mold/third-party/zlib/examples/gzlog.c

Source group: `group-007430-c7f5c3d537bb`
Grouped report: `Docs/researches/groups/group-007430-c7f5c3d537bb_research.md`

## `sources/mold/third-party/zlib/examples/gzlog.c`

Purpose: append-oriented gzip log implementation with crash recovery. It keeps recent appends uncompressed in stored blocks, periodically recompresses them, and tracks operation state in a custom gzip extra field plus auxiliary files.

Important symbols/configuration:
- Operational constants: `PATIENCE` (stale lock timeout), `MAX_STORE` (stored block KB cap), `TRIGGER` (compress threshold), `DICT` (32 KiB history), operation enums `NO_OP`, `APPEND_OP`, `COMPRESS_OP`, `REPLACE_OP`.
- File-format helpers/macros: `PULL2/4/8`, `PUT2/4/8`, fixed header/body arrays `log_gzhead`, `log_gzext`, `log_gzbody`.
- Internal `struct log` tracks file descriptors, path suffix workspace, stored-block offsets, CRC/length for compressed and total data, lock ownership metadata.
- Locking/recovery: `log_lock`, `log_touch`, `log_check`, `log_unlock`, `log_head`, `log_mark`, `log_recover`, `log_log`.
- Mutation flows: `log_last`, `log_append`, `log_replace`, `log_compress`, plus public wrappers `gzlog_open`, `gzlog_write`, `gzlog_compress`, `gzlog_close`.
- `GZLOG_DEBUG` plus `BAIL()` inject deterministic mid-operation failures for recovery testing.

Dependencies:
- Public zlib APIs: `crc32`, `deflateInit2`, `deflateSetDictionary`, `deflatePrime`, `deflate`, `deflateEnd`.
- POSIX file operations, fsync/truncate/rename/stat/utimes, time APIs.
- Public interface is declared in `gzlog.h`.

Integration role:
- This is the most application-like example in the group: a small resilient storage layer built on gzip/deflate mechanics.
- Exercises several advanced deflate features from the core library, especially raw deflate continuation via saved bits and dictionaries.

Risks:
- Crash-safety depends on the stated assumption that rewriting the extra field is effectively atomic.
- Complex state machine spread across `.gz`, `.add`, `.dict`, `.temp`, `.lock`, and `.repairs`; correctness depends on disciplined ordering and `fsync()`.
- Locking uses lock-file mtime heuristics and can misbehave under unusual clock/filesystem semantics.
- `gzlog_write()` and `gzlog_compress()` are not portable to non-POSIX environments as written.

Study notes:
- Read the large design comment first; the implementation follows it closely.
- Best path: `gzlog_open()` -> `log_open()` -> `log_head()`/`log_recover()` -> `gzlog_write()` -> `log_append()` -> optional `gzlog_compress()`/`log_compress()`.
- The custom gzip extra field layout is central; understand that before the code paths.
