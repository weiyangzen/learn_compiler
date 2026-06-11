# Research: sources/mold/third-party/zlib/contrib/dotzlib/DotZLib/ChecksumImpl.cs

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/contrib/dotzlib/DotZLib/ChecksumImpl.cs`
- Managed checksum wrapper layer for CRC32 and Adler-32. It provides a common abstract base and two concrete implementations that P/Invoke into `ZLIB1.dll`.
- Important symbols/config: `ChecksumGeneratorBase` owns `_current` and string/byte overloads; `CRC32Checksum` imports `crc32`, `AdlerChecksum` imports `adler32`, both pin arrays with `GCHandle` and update `_current`.
- Dependencies/integration: depends on interfaces from `DotZLib.cs`, `System.Runtime.InteropServices`, and exported zlib ABI names in `ZLIB1.dll`.
- Risks/study notes: both wrappers pass buffer pointers via `AddrOfPinnedObject().ToInt32()+offset`, which is 32-bit-specific and unsafe on 64-bit runtimes; null handling relies on later `data.Length` access or pinning rather than explicit argument checks.
