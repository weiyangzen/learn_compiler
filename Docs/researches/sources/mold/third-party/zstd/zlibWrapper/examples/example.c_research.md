# Research: sources/mold/third-party/zstd/zlibWrapper/examples/example.c

Source group: `group-007455-a76e74455861`
Grouped report: `Docs/researches/groups/group-007455-a76e74455861_research.md`

## `sources/mold/third-party/zstd/zlibWrapper/examples/example.c`
Purpose: zlib example program adapted to compile against `zstd_zlibwrapper.h`, demonstrating that the wrapper can satisfy common zlib APIs and optionally route compression through zstd.

Important symbols/configuration:
- Uses standard zlib-style API surface: `compress/uncompress`, `deflate/inflate`, `gz*`, dictionary APIs.
- Wrapper-specific branch: `ZWRAP_isUsingZSTDcompression()` prints zstd version and disables `test_flush()` / `test_sync()` when zstd compression is active because those behaviors are unsupported by the wrapper.
- Test corpus is expanded versus upstream original: `hello` and `dictionary` strings are longer to better exercise wrapper behavior.

Dependencies:
- `zstd_zlibwrapper.h` instead of `zlib.h`.
- Standard C runtime; optional `Z_SOLO` compatibility path supplies custom allocators.

Integration role:
- Serves as a compatibility smoke test and example consumer for wrapper users.
- Exercises gzip-style file APIs, streaming APIs, dynamic compression-level changes, and preset dictionaries through the wrapper layer.

Risks:
- It assumes zlib semantics even when wrapper is backed by zstd; unsupported or only partially compatible operations are papered over by conditional skips rather than abstracted.
- The dictionary and string changes mean results are no longer a byte-for-byte baseline against upstream zlib example output.
- Error handling is process-terminating; it is good for tests, not reusable embedding.

Study notes:
- Compare with `example_original.c` to isolate wrapper-specific compatibility edits.
- The explicit skip of flush/sync tests is a concise statement of the wrapper’s semantic gap.
