# Research: sources/mold/third-party/zlib/examples/gzjoin.c

Source group: `group-007430-c7f5c3d537bb`
Grouped report: `Docs/researches/groups/group-007430-c7f5c3d537bb_research.md`

## `sources/mold/third-party/zlib/examples/gzjoin.c`

Purpose: joins multiple gzip files into one gzip member without recompressing payloads, by clearing intermediate final-block bits, aligning boundaries, and combining trailer CRC/length metadata.

Important symbols/configuration:
- `bin` is a buffered file reader with helpers `bopen()`, `bload()`, `bget()`, `bskip()`, `bget4()`.
- `gzhead()` parses/skips gzip headers.
- `gzinit()` writes a canonical minimal gzip header.
- `gzcopy()` inflates with `Z_BLOCK`, copies compressed bytes while possibly clearing the last-block bit, inserts empty blocks as needed to restore byte alignment, and combines per-member CRCs with `crc32_combine()`.

Dependencies:
- Public zlib APIs: `crc32`, `crc32_combine`, `inflateInit2`, `inflate`, `inflateEnd`.
- Standard/POSIX I/O.

Integration role:
- Example tooling for format-preserving gzip stream surgery.
- Shows one use case for `inflate(..., Z_BLOCK)` and combined CRC computation across members.

Risks:
- Trusts input trailers more than it fully validates member integrity; comments say it assumes completeness/correctness beyond header and decompression.
- Bit-boundary and empty-block insertion logic is subtle and highly format-specific.
- Error handling exits immediately, leaving partial stdout output.

Study notes:
- `gzcopy()` is the main study target. It shows how block-boundary metadata from `inflate()` can be converted into a physically rewritten combined stream.
- Good companion to `gznorm.c`, which similarly rewrites deflate member boundaries.
