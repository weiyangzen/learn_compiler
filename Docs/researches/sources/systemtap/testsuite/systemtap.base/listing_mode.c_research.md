# Research: sources/systemtap/testsuite/systemtap.base/listing_mode.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/listing_mode.c`
- Dual-mode C fixture (`LISTING_MODE_MAIN` or `LISTING_MODE_LIB`) crafted for source listing tests with carefully calibrated line numbers.
- Important symbols: `globalvar`, `inln/libinln`, `bar/libbar`, `foo/libfoo`, labels `main_label`/`lib_label`, and SDT probes `main:mark` and `lib:mark`.
- Integration role: exercises listing mode over executable and library code, including inline functions, external calls, and marker lines.
- Risks/study notes: line-number stability is explicitly part of the test contract; edits would likely break `.exp` expectations.
