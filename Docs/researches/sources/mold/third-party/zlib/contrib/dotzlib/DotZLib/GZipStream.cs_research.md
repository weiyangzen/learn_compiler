# Research: sources/mold/third-party/zlib/contrib/dotzlib/DotZLib/GZipStream.cs

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/contrib/dotzlib/DotZLib/GZipStream.cs`
- .NET `Stream` wrapper over zlib’s `gz*` file API, supporting compressed file read/write in gzip format.
- Important symbols/config: imports `gzopen`, `gzclose`, `gzwrite`, `gzread`, `gzgetc`, `gzputc`; constructors choose `"wb<level>"` or `"rb"`; overrides `Read`, `Write`, `ReadByte`, `WriteByte`, and disables seeking/length/position.
- Dependencies/integration: depends on `ZLIB1.dll` file-oriented ABI and standard `System.IO.Stream`.
- Risks/study notes: pointer arithmetic again uses `ToInt32()`, so 64-bit safety is poor; `Dispose()` hides rather than overrides `Stream.Dispose(bool)`, and flushing is a no-op by design, which may surprise stream consumers.
