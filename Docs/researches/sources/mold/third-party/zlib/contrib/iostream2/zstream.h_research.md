# Research: sources/mold/third-party/zlib/contrib/iostream2/zstream.h

Source group: `group-007428-2663f4fbcdaa`
Grouped report: `Docs/researches/groups/group-007428-2663f4fbcdaa_research.md`

## `sources/mold/third-party/zlib/contrib/iostream2/zstream.h`
- Purpose: legacy C++ wrapper over zlib `gz*` APIs, exposing `izstream`/`ozstream` for binary object I/O plus a lightweight ASCII path through `ostrstream`.
- Important symbols: `zstringlen` encodes string length as either one byte or `255` plus a `size_t`; `read()`/`write()` templates serialize raw object bytes; `operator>` and `operator<` are overloaded for binary extraction/insertion; `operator<<` routes formatted output into an internal `ostrstream`.
- Dependencies/config: relies on old pre-standard headers (`<strstream.h>`), C stdio `FILE*`, and `zlib.h`; `_WIN32` path forces binary file mode via `setmode(fileno(fp), O_BINARY)`.
- Integration role: standalone contrib adapter for projects using zlib but not modern iostream abstractions; it directly wraps `gzopen`, `gzdopen`, `gzread`, `gzwrite`, `gzflush`, `gzclose`.
- Risks: raw object serialization is ABI-fragile across endianness, padding, and `size_t` width; `close()` calls `gzclose(m_fp)` even if `m_fp` is null; no read/write result validation; `ostrstream::str()` ownership is manual and old-library-dependent.
- Study notes: the string format here is custom, not gzip metadata; binary and ASCII paths are separate, with `os_flush()` bridging formatted text into compressed output.
