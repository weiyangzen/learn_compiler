# Research: sources/mold/third-party/zlib/contrib/iostream/test.cpp

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/contrib/iostream/test.cpp`
- Minimal example program for the legacy iostream wrapper. It writes gzip-compressed data to stdout using `gzofstream` and adjusts compression level mid-stream.
- Important symbols/config: constructs `gzofstream os(1, ios::out)`, uses both manipulator and function-call forms of `setcompressionlevel`, and expects output to be pipeable through `zcat`.
- Dependencies/integration: depends on `zfstream.h` and thus the contrib iostream wrapper over zlib’s `gz*` API.
- Risks/study notes: purely demonstrative; uses pre-standard iostream headers/types consistent with the rest of this contrib.
