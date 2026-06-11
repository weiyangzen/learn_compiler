# Research: sources/mold/third-party/zlib/examples/gzlog.h

Source group: `group-007430-c7f5c3d537bb`
Grouped report: `Docs/researches/groups/group-007430-c7f5c3d537bb_research.md`

## `sources/mold/third-party/zlib/examples/gzlog.h`

Purpose: public API for the `gzlog` appendable/recoverable gzip log facility.

Important symbols/configuration:
- Opaque handle type `typedef void gzlog;`.
- Public functions: `gzlog_open(char *path)`, `gzlog_write(gzlog *log, void *data, size_t len)`, `gzlog_compress(gzlog *log)`, `gzlog_close(gzlog *log)`.
- Contract documents auxiliary files created from the path prefix: `.gz`, `.dict`, `.temp`, `.add`, `.lock`, `.repairs`.

Dependencies:
- Requires `size_t` in declarations; intended to be included alongside standard headers in consumers.
- Backed by `gzlog.c`.

Integration role:
- Clean API boundary isolating the complicated recovery/compression machinery behind an opaque pointer.

Risks:
- API is simple, but semantics include blocking on stale locks and possible automatic recovery work during `gzlog_open()`.
- No explicit versioning or thread-safety guarantees in the header.

Study notes:
- The header comments are effectively the user guide; pair with `gzlog.c` only if you need implementation details.
