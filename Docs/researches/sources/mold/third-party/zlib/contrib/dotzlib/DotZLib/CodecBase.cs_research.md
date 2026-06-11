# Research: sources/mold/third-party/zlib/contrib/dotzlib/DotZLib/CodecBase.cs

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/contrib/dotzlib/DotZLib/CodecBase.cs`
- Abstract managed base for streaming codecs. It owns pinned input/output buffers, a marshalled `ZStream`, checksum tracking, and the `DataAvailable` event contract.
- Important symbols/config: `kBufferSize = 16384`, `_ztream`, `_inBuffer`, `_outBuffer`, `copyInput()`, `resetOutput()`, `setChecksum()`, `OnDataAvailable()`, and abstract `Add()`, `Finish()`, `CleanUp()`.
- Dependencies/integration: depends on `ZStream` and interfaces from `DotZLib.cs`; derived classes call into zlib using the pinned buffers and event-driven output delivery.
- Risks/study notes: destructor/`Dispose` pattern is manual and does not call `GC.SuppressFinalize`; correctness depends on derived `CleanUp()` tolerating repeated or partially initialized calls.
