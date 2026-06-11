# Research: sources/mold/third-party/zstd/tests/test-zstd-versions.py

Source group: `group-007454-8c1589769135`
Grouped report: `Docs/researches/groups/group-007454-8c1589769135_research.md`

## `sources/mold/third-party/zstd/tests/test-zstd-versions.py`
Purpose: large interoperability test that builds historical zstd releases, compresses test data and dictionaries with each version, and checks cross-version decompression.

- Clones the full upstream zstd repo into `tests/versionsTest/zstd`, enumerates tags matching `vX.Y.Z`, and also includes `vdevel`.
- Builds each historical `zstd` binary and, for `v0.5.0`, a separate `dictBuilder`. Current-head builds come from the local `programs` directory.
- Creates deterministic dictionaries from copied source files, with special handling for old releases and fallback to the head-generated dictionary if dictionary creation fails.
- Produces many compressed artifacts at different levels, deduplicates identical outputs, and then verifies both no-dictionary and dictionary-based decompression against `README.md`.
- Dependencies: `git`, `make`, Python `subprocess`, a writable temp tree, and a source checkout with historical compatibility.
- Integration role: end-to-end compatibility regression across versions and dictionary formats, closer to release engineering than unit testing.
- Risks: heavy, networked, and environment-sensitive. String comparison on tags (`t >= 'v0.5.0'`) is lexicographic, which works for the visible version range but is fragile in principle. The script mutates temp directories extensively and assumes older build systems still work with the host toolchain.
- Study notes: the key coverage is not just frame decompression across versions, but also dictionary training/use behavior over time.
