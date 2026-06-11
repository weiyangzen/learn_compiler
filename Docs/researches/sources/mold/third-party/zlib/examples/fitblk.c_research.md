# Research: sources/mold/third-party/zlib/examples/fitblk.c

Source group: `group-007430-c7f5c3d537bb`
Grouped report: `Docs/researches/groups/group-007430-c7f5c3d537bb_research.md`

## `sources/mold/third-party/zlib/examples/fitblk.c`

Purpose: example program that compresses stdin into approximately a requested fixed output size using three passes of compress/decompress/recompress.

Important symbols/configuration:
- `RAWLEN` is the stack buffer size for intermediate raw data.
- `EXCESS` and `MARGIN` are empirically chosen constants controlling overshoot and safe completion.
- `partcompress()` fills an output buffer by deflating file input until full or EOF.
- `recompress()` inflates a compressed prefix and immediately deflates the recovered bytes into another stream.
- `main()` orchestrates initial compression, near-fit recompression, and final recompression.

Dependencies:
- Uses public zlib APIs: `deflateInit`, `deflate`, `deflateReset`, `deflateEnd`, `inflateInit`, `inflate`, `inflateReset`, `inflateEnd`.
- Standard I/O and `assert()`.

Integration role:
- Demonstrates zlib stream reset/reuse and how output size can be tuned without changing zlib internals.
- Depends on deflate stream determinism being close enough across passes for the heuristic to work.

Risks:
- Heuristic, not exact: comments say shortfall is usually small, not guaranteed minimal.
- `MARGIN` must be sufficient or the final `assert(ret == Z_STREAM_END)` trips.
- Uses `strtol()` validation incorrectly: `if (argv[1][0] != 0)` checks the original argument, not the end pointer, so numeric parsing validation is suspect.

Study notes:
- Useful if you need to understand practical stream reuse patterns.
- Read the top-level approach comment before the code; the code mirrors that description closely.
