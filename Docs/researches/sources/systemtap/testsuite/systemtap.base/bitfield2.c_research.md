# Research: sources/systemtap/testsuite/systemtap.base/bitfield2.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/bitfield2.c`
- Bitfield and struct-layout fixture with labeled statements around `printf` calls.
- Important symbols: global `struct foo f`, local `g`, bitfields `a/b/d`, labels `f3`/`f4`.
- Integration role: tests bitfield extraction and statement/label mapping in emitted debug info.
- Risks/study notes: `f.d = 4` overflows a 3-bit signed field on many ABIs, so exact printed value may depend on implementation details.
