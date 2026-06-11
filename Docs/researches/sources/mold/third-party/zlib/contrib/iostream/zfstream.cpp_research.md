# Research: sources/mold/third-party/zlib/contrib/iostream/zfstream.cpp

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/contrib/iostream/zfstream.cpp`
- Implementation of a legacy C++ stream-buffer wrapper around zlib `gzFile`.
- Important symbols/config: `gzfilebuf` handles `open`, `attach`, `close`, `underflow`, `overflow`, `sync`, `flushbuf`, `fillbuf`; `gzfilestream_common`, `gzifstream`, and `gzofstream` wrap that buffer into stream classes.
- Dependencies/integration: depends on `zfstream.h` and zlib `gzopen/gzdopen/gzread/gzwrite/gzsetparams`; integrates gzip file access into old-style iostream abstractions.
- Risks/study notes: `seekoff()` is unimplemented and always returns `EOF`; compression level is hard-coded to `'9'` on open/attach for writers unless later changed; this is legacy `<fstream.h>`-era code, not modern C++ streams.
