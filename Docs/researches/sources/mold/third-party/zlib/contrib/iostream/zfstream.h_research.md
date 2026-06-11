# Research: sources/mold/third-party/zlib/contrib/iostream/zfstream.h

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/contrib/iostream/zfstream.h`
- Header for the legacy gzip iostream wrapper classes and manipulators.
- Important symbols/config: declares `gzfilebuf`, `gzfilestream_common`, `gzifstream`, `gzofstream`, plus template manipulator helper `gzomanip<T>` and convenience functions `setcompressionlevel` / `setcompressionstrategy`.
- Dependencies/integration: includes `<fstream.h>` and `zlib.h`; the wrapper sits directly on top of zlib `gzFile` semantics while exposing streambuf/istream/ostream interfaces.
- Risks/study notes: uses obsolete pre-standard headers and `ios` APIs, so portability to modern C++ toolchains may be limited; no random-access support is promised beyond the stub `seekoff()` declaration.
