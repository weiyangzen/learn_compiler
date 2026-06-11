# Research: sources/perfetto/src/tools/tracing_proto_extensions_main.cc

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/tools/tracing_proto_extensions_main.cc`
- CLI wrapper around `GenerateExtensionDescriptors`, with optional gzip output.
- Important symbols: `kUsage`, `GzipCompress` behind `PERFETTO_ZLIB`, `Main`.
- Dependencies: build flags, zlib optionally, Perfetto file/getopt/version/logging helpers, local library header.
- Integration role: operational command for producing merged extension descriptor blobs from registry JSON.
- Risks/study notes: `root_dir` is derived from the first `-I` path rather than the JSON file’s directory; `--gzip` parses via long option value `'g'` even though `'g'` is absent from the short-option string, so long form works but short `-g` would not.
