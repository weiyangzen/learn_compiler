# Research: sources/mold/third-party/zlib/contrib/dotzlib/DotZLib/UnitTests.cs

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/contrib/dotzlib/DotZLib/UnitTests.cs`
- Optional NUnit 2 test suite for DotZLib, compiled only if `nunit` is defined.
- Important symbols/config: exercises `CircularBuffer`, checksum wrappers, `Info`, `Deflater`/`Inflater`, and `GZipStream`; the version test expects `"1.3.1"` and 32-bit type sizes.
- Dependencies/integration: depends on NUnit and the managed wrappers plus a working `ZLIB1.dll`.
- Risks/study notes: tests hard-code 32-bit pointer/offset expectations, reinforcing that the binding targets 32-bit zlib interop; with `#define nunit` commented out, the file is inert by default.
