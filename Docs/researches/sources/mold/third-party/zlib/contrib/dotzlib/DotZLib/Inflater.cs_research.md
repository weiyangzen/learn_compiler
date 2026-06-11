# Research: sources/mold/third-party/zlib/contrib/dotzlib/DotZLib/Inflater.cs

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/contrib/dotzlib/DotZLib/Inflater.cs`
- Managed decompressor wrapper around zlib inflate.
- Important symbols/config: imports `inflateInit_`, `inflate`, `inflateReset`, `inflateEnd`; constructor initializes from `Info.Version`; `Add()` and `Finish()` parallel `Deflater` but drive inflate.
- Dependencies/integration: derives from `CodecBase` and shares the same pinned-buffer/event model with the compressor.
- Risks/study notes: it appears to repeat the same offset bug as `Deflater` by setting `inputIndex = offset` but bounding the loop with `inputIndex < total` where `total = count`; output only surfaces through the event.
