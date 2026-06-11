# Research: sources/mold/third-party/zlib/contrib/iostream3/zfstream.h

Source group: `group-007428-2663f4fbcdaa`
Grouped report: `Docs/researches/groups/group-007428-2663f4fbcdaa_research.md`

## `sources/mold/third-party/zlib/contrib/iostream3/zfstream.h`
- Purpose: public interface for the iostream3 gzip stream classes and compression manipulator.
- Important symbols: `gzfilebuf`, `gzifstream`, `gzofstream`, and template `gzomanip2`; inline `setcompression(gzofstream&, int, int)` mutates the underlying `gzfilebuf`.
- Dependencies/config: includes `<istream>`, `<ostream>`, and `zlib.h`; relies on C++ streambuf virtual hooks like `showmanyc`, `underflow`, `overflow`, `setbuf`, `sync`.
- Integration role: exports the ABI and behavior surface for gzip-backed C++ streams; callers interact almost entirely through this header.
- Risks: interface documents missing features explicitly, so callers expecting filebuf parity may break on seeking or putback; the manipulator API is custom and only targets `gzofstream`.
- Study notes: the header is the best map of design intent: gzip streams should feel like standard streams, but only for sequential read or sequential write.
