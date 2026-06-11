# Research: sources/perfetto/src/trace_processor/util/zip_reader.h

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_processor/util/zip_reader.h`
- Purpose: public API and state layout for streaming ZIP parsing and retained file access.
- Important symbols: `ZipFile`, `ZipReader`, `kZipFileHdrSize`, nested `ZipFile::Header`, `ZipReader::FileParseState`.
- Dependencies: Perfetto `Status/StatusOr`, `TraceBlobView`, `GzipDecompressor`, `TraceBlobViewReader`.
- Integration role: exposes move-only `ZipFile` objects independent from the reader, enabling callers to keep selected compressed entries and discard parser state.
- Risks/study notes: header comments state non-security-sensitive usage; `TakeFiles()` is the main memory-release hook; `FileParseState` embeds a raw-deflate decompressor, so parser instances are stateful and not reusable concurrently.
