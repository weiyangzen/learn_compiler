# Research: sources/mold/third-party/zlib/examples/gznorm.c

Source group: `group-007430-c7f5c3d537bb`
Grouped report: `Docs/researches/groups/group-007430-c7f5c3d537bb_research.md`

## `sources/mold/third-party/zlib/examples/gznorm.c`

Purpose: normalizes a gzip stream into a single-member canonical gzip stream without recompressing. It strips variable header metadata, concatenates members at the deflate-bit level, removes trailing empty fixed blocks, and recomputes overall trailer values.

Important symbols/configuration:
- Platform-specific `SET_BINARY_MODE` protects stdin/stdout on DOS/Windows-like systems.
- `aprintf()` builds heap-allocated error messages.
- `BYE(...)` centralizes cleanup/error return.
- `gzip_normalize()` implements a member-processing state machine: `BETWEEN`, `HEAD`, `BLOCK`, `TAIL`.
- Maintains a cross-member output bit buffer (`buf`, `num`) and accumulates total CRC/length using `crc32_combine()` semantics at trailer parsing time.
- `CHUNK` sizes both input buffering and scratch inflate output.

Dependencies:
- Public zlib APIs: `inflateInit2`, `inflate`, `inflateReset`, `inflateEnd`, `crc32_combine`.
- Standard C I/O and error/reporting libraries.

Integration role:
- Example of advanced member-level gzip rewriting that preserves compressed blocks rather than re-encoding data.
- Another direct consumer of `inflate(..., Z_BLOCK)` block-boundary metadata.

Risks:
- Bit-buffer manipulation in `BLOCK` state is intricate; stored-block byte resynchronization and empty fixed-block excision are easy to break.
- Empty input is intentionally converted into an empty normalized gzip stream.
- `BYE` calls `inflateEnd(&strm)` even after `inflateEnd()` may already have been called later in the function comment path; the macro comment says this is permitted, but it relies on zlib’s tolerance.

Study notes:
- The state-machine comments are unusually strong and worth following line by line.
- Compare its block-copy logic with `gzjoin.c`: both rewrite deflate members without full recompression, but `gznorm` also canonicalizes headers and forces a single member.
