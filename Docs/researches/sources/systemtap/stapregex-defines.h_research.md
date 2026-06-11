# Research: sources/systemtap/stapregex-defines.h

Source group: `group-007663-432ce6ba87ee`
Grouped report: `Docs/researches/groups/group-007663-432ce6ba87ee_research.md`

## `sources/systemtap/stapregex-defines.h`
- Central low-level regex engine constants.
- Defines `NUM_REAL_CHARS` as `129`, not `128`, reserving value `128` as a synthetic “unknown character” bucket while remaining effectively ASCII-only.
- Defines `rchar` as `unsigned char`.
- Integration role: shapes NFA/DFA table sizing and non-ASCII fallback handling throughout the regex compiler.
- Risk/study note: the “ASCII only” restriction is structural, not merely a policy; higher-byte input is intentionally collapsed into the sentinel bucket.
