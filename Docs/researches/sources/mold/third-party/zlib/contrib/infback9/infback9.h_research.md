# Research: sources/mold/third-party/zlib/contrib/infback9/infback9.h

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/contrib/infback9/infback9.h`
- Public header for the deflate64 back-inflate contrib API.
- Important symbols/config: declares `inflateBack9`, `inflateBack9End`, `inflateBack9Init_`, and convenience macro `inflateBack9Init(strm, window)`.
- Dependencies/integration: requires `zlib.h` first, reuses zlib callback typedefs `in_func`/`out_func`, and expects a caller-supplied 64 KiB window.
- Risks/study notes: explicitly marked unsupported and warns about 16-bit `int` edge cases for the output callback length parameter.
