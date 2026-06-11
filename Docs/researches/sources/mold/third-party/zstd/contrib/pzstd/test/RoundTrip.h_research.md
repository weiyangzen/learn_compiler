# Research: sources/mold/third-party/zstd/contrib/pzstd/test/RoundTrip.h

Source group: `group-007434-9840c6db60cc`
Grouped report: `Docs/researches/groups/group-007434-9840c6db60cc_research.md`

## `sources/mold/third-party/zstd/contrib/pzstd/test/RoundTrip.h`
- Purpose: shared test helpers for compress-then-decompress validation.
- Important symbols/deps: `check()` byte-compares two files in 1 KiB chunks; `roundTrip()` mutates an `Options` object to run `pzstdMain()` twice with temp filenames.
- Risks/study notes: `roundTrip()` mutates the caller’s `Options`, so tests must treat it as destructive. It also uses `tmpnam`, with the same temp-file caveat.
