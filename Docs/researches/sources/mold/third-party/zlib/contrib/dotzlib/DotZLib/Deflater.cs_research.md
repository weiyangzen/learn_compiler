# Research: sources/mold/third-party/zlib/contrib/dotzlib/DotZLib/Deflater.cs

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/contrib/dotzlib/DotZLib/Deflater.cs`
- Managed compressor wrapper around zlib deflate.
- Important symbols/config: imports `deflateInit_`, `deflate`, `deflateReset`, `deflateEnd`; constructor uses `Info.Version` and `Marshal.SizeOf(_ztream)`; `Add()` feeds chunks with `FlushTypes.None`, `Finish()` drains with `FlushTypes.Finish` and resets the stream.
- Dependencies/integration: derives from `CodecBase`, uses `CompressLevel`, and expects `ZLIB1.dll` exports compatible with the marshalled `ZStream`.
- Risks/study notes: `Add()` uses `int total = count` and compares `inputIndex < total` even though `inputIndex` starts at `offset`, so non-zero offsets appear mishandled; event delivery only flushes when output fills or on finish, so callers must consume `Finish()`.
