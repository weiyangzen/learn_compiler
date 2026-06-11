# Research: sources/mold/third-party/zlib/contrib/dotzlib/DotZLib/DotZLib.cs

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/contrib/dotzlib/DotZLib/DotZLib.cs`
- Core managed type definitions for the DotZLib binding: enums, exception, interfaces, the marshalled `ZStream`, and `Info` introspection over `ZLIB1.dll`.
- Important symbols/config: `FlushTypes`, `CompressLevel`, `ZLibException`, `ChecksumGenerator`, `Codec`, `DataAvailableHandler`, `ZStream`, and `Info` methods/properties including `zlibCompileFlags()` and `zlibVersion()`.
- Dependencies/integration: defines the ABI bridge shape for all other DotZLib classes; `Info` decodes zlib compile flags into type sizes and debug/assembly toggles.
- Risks/study notes: `ZStream` uses several `uint` fields for pointers/function pointers and `Pack=4`, which is fragile for 64-bit interop; managed ABI assumptions are tightly coupled to a specific native zlib layout.
