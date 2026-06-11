# Research: sources/mold/third-party/zlib/examples/gun.c

Source group: `group-007430-c7f5c3d537bb`
Grouped report: `Docs/researches/groups/group-007430-c7f5c3d537bb_research.md`

## `sources/mold/third-party/zlib/examples/gun.c`

Purpose: standalone gunzip/uncompress utility demonstrating `inflateBack()` for gzip and a custom LZW decoder for Unix `compress` streams.

Important symbols/configuration:
- Input/output callback structs `ind` and `outd` support `inflateBack()`.
- `in()` refills a buffered input chunk; `out()` writes output while updating CRC/length.
- `lunpipe()` implements Unix compress (LZW) decompression, including clear-code handling and dynamic code widths.
- `gunpipe()` parses gzip headers/trailers, supports concatenated members, and dispatches LZW vs gzip based on magic bytes.
- `gunzip()` manages files, metadata copy, cleanup, and error mapping.

Dependencies:
- Public zlib APIs: `inflateBackInit`, `inflateBack`, `inflateBackEnd`, `crc32`.
- POSIX file/metadata syscalls (`open`, `read`, `write`, `close`, `stat`, `chmod`, `chown`, `utime`, `unlink`).

Integration role:
- Demonstrates low-level pull/push decompression and manual gzip framing validation.
- Independent example binary; not part of core library runtime.

Risks:
- Manual format parsing is dense and byte-sensitive.
- Suffix stripping in `main()` does unchecked `len - 3`/`len - 2` indexing; very short names would be unsafe.
- Global work buffers make it non-reentrant/thread-unsafe as written.

Study notes:
- For zlib-specific learning, focus on `gunpipe()` and how `inflateBack()` is fed.
- `lunpipe()` is separate legacy-format logic and can be studied independently.
