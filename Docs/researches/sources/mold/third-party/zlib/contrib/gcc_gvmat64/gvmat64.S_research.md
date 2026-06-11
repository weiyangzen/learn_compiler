# Research: sources/mold/third-party/zlib/contrib/gcc_gvmat64/gvmat64.S

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/contrib/gcc_gvmat64/gvmat64.S`
- Hand-written x86_64 assembly implementation of `longest_match` for deflate, intended as an optimized replacement for the hot LZ77 match-finding path.
- Important symbols/config: exports `longest_match` and `match_init`, defines many hard-coded `deflate_state` field offsets (`dsWSize`, `dsPrev`, `dsNiceMatch`, etc.), uses a 64-bit compare loop over the window, and mixes Intel syntax with temporary `.att_syntax` jumps via `BEFORE_JMP`/`AFTER_JMP`.
- Dependencies/integration: tightly coupled to zlib’s internal `deflate_state` layout and compiler ABI assumptions; intended to be linked into zlib builds on supported x86_64 toolchains.
- Risks/study notes: the file explicitly warns that struct layout changes can break it catastrophically; field offsets are ABI-sensitive and version-sensitive, so this is high-maintenance binary-tooling code.
