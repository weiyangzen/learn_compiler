# Research: sources/perfetto/src/trace_processor/util/zip_reader_unittest.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_processor/util/zip_reader_unittest.cc`
- Purpose: validates one-shot and byte-at-a-time parsing, malformed ZIP handling, lookup, decompression, and line streaming.
- Important symbols: `kTestZip`, `ValidateTestZip`, tests for invalid signature/version, truncation, `Find`, `DecompressLines`, decompression failure.
- Dependencies: `TraceBlob`, `TraceBlobView`, gtest/gmock, status matchers, optional zlib build flag.
- Integration role: defines expected parser behavior for partial input and confirms central file metadata and payload decoding.
- Risks/study notes: coverage is strong for happy path and some corruption cases, but does not cover ZIP64/encryption/data-descriptor ZIPs or duplicate filenames.
