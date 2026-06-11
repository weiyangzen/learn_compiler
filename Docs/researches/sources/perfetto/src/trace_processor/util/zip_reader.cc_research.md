# Research: sources/perfetto/src/trace_processor/util/zip_reader.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_processor/util/zip_reader.cc`
- Purpose: incremental ZIP parser for trace-processor utilities; reads local file headers and compressed payloads without needing the central directory.
- Important symbols: `ZipReader::Parse`, `TryParseHeader/Filename/SkipBytes/CompressedData`, `TryParseUnsizedCompressedData`, `ZipFile::Decompress`, `DecompressLines`, `GetDatetime`.
- Dependencies: `TraceBlobViewReader` for chunked input, `GzipDecompressor` for raw deflate, optional zlib CRC32 via `PERFETTO_ZLIB`, Perfetto status/logging macros.
- Integration role: turns streamed blobs into retained `ZipFile` entries; supports both whole-buffer decompression and line streaming for large text members.
- Risks: only supports classic ZIP features (`version<=20`, no zip64/encryption, only store/deflate); central directory is ignored; duplicate/path-traversal issues are explicitly not handled; streaming data-descriptor path finds payload end by attempting decompression, so malformed streams surface late.
