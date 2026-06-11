# Research: sources/mold/third-party/zlib/contrib/iostream3/test.cc

Source group: `group-007428-2663f4fbcdaa`
Grouped report: `Docs/researches/groups/group-007428-2663f4fbcdaa_research.md`

## `sources/mold/third-party/zlib/contrib/iostream3/test.cc`
- Purpose: example/test driver for the newer `gzifstream`/`gzofstream` classes built on `gzfilebuf`.
- Important symbols: exercises buffered and “unbuffered” modes via `rdbuf()->pubsetbuf(0,0)`, and runtime compression selection via the `setcompression()` manipulator.
- Dependencies/config: includes `zfstream.h` and standard `<iostream>`; assumes zlib compression constants like `Z_NO_COMPRESSION`.
- Integration role: demonstrates the intended standard-iostream-style API for contrib/iostream3, including `getline`, stream insertion, and buffer inspection with `in_avail()`.
- Risks: it is a demo rather than a real test, so failures are observational; unbuffered mode still uses a minimal get buffer by design, which may surprise readers expecting fully unbuffered behavior.
- Study notes: useful for understanding how `gzfilebuf` maps standard stream operations onto gzip storage, especially compression manipulation and buffer policy changes.
