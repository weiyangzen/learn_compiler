# Research: sources/mold/third-party/zlib/contrib/blast/blast.h

Source group: `group-007427-8251537eaf7b`
Grouped report: `Docs/researches/groups/group-007427-8251537eaf7b_research.md`

## `sources/mold/third-party/zlib/contrib/blast/blast.h`
- Public interface for the `blast` contrib decoder. It documents the callback contract, unused-input reporting, and numeric return codes.
- Important symbols/config: callback typedefs `blast_in` and `blast_out`, public `blast()` signature, and error meanings `2`, `1`, `0`, `-1`, `-2`, `-3`.
- Dependencies/integration: standalone header; consumers provide input/output adapters and optionally seed `left`/`in` with prefetched input.
- Risks/study notes: API is intentionally low-level and buffer-oriented; documentation explicitly warns about binary mode for stdio-backed callers.
