# Research: sources/mold/third-party/zlib/examples/gzappend.c

Source group: `group-007430-c7f5c3d537bb`
Grouped report: `Docs/researches/groups/group-007430-c7f5c3d537bb_research.md`

## `sources/mold/third-party/zlib/examples/gzappend.c`

Purpose: appends new data to an existing gzip file without recompressing the whole file, by reopening the prior deflate stream, clearing the old final-block bit, priming deflate with leftover bits, and seeding the dictionary from the last 32 KiB of history.

Important symbols/configuration:
- `LGCHUNK`, `CHUNK`, `DSIZE` size buffered I/O and dictionary/history windows.
- `gcd()` and `rotate()` support in-place rotation of the saved 32 KiB window when it wrapped.
- `file` abstraction plus helpers `readin()`, `readmore()`, `skip()`, `gzheader()`, `read4()`.
- `gzscan()` parses and inflates the existing gzip file, finds the last deflate-block bit position, validates trailer, reconstructs dictionary/history, initializes a raw deflater, and primes leftover bits with `deflatePrime()`.
- `gztack()` compresses appended input and writes a new trailer.

Dependencies:
- Public zlib APIs: `inflateInit2`, `inflate`, `inflateEnd`, `deflateInit2`, `deflateSetDictionary`, `deflatePrime`, `deflate`, `deflateEnd`, `crc32`.
- POSIX file APIs and seeking.

Integration role:
- Example of bit-accurate gzip mutation using zlib stream primitives.
- Relies directly on semantics provided by `deflateSetDictionary()` and `deflatePrime()` from `deflate.c`.

Risks:
- Failures can corrupt the target gzip file; the comment explicitly warns about this.
- Correctness depends on locating and rewriting the exact last-block bit and preserving trailing partial-byte state.
- Assumes seekable writable gzip input and single-member style continuation behavior.

Study notes:
- `gzscan()` is the key routine; it combines gzip parsing, inflate block-boundary inspection (`Z_BLOCK`), trailer validation, and re-entry into raw deflate.
- Compare its approach with `gzjoin.c` and `gznorm.c`; all three manipulate block boundaries but for different end goals.
