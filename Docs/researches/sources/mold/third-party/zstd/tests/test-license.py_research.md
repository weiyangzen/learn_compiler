# Research: sources/mold/third-party/zstd/tests/test-license.py

Source group: `group-007454-8c1589769135`
Grouped report: `Docs/researches/groups/group-007454-8c1589769135_research.md`

## `sources/mold/third-party/zstd/tests/test-license.py`
Purpose: repository hygiene test that scans source files for the expected Meta copyright and dual-license boilerplate.

- Walks fixed subtrees under `doc`, `examples`, `lib`, `programs`, `tests`, and `contrib/linux-kernel`, excluding `contrib/linux-kernel/test/include`.
- Targets suffixes `.c`, `.h`, `Makefile`, `.mk`, `.py`, `.S`, reading at most the first 10 KB / 50 lines.
- `valid_copyright()` rejects years and requires exact `Meta Platforms, Inc` plus ` (c) ` formatting.
- `valid_license()` checks the four expected license lines in sequence. Per-file exception sets handle imported or variant-license files.
- Integration role: CI-style policy check for source headers.
- Risks: deliberately strict string matching means innocuous formatting edits or different copyright styles fail the test.
- Study notes: this script is about source-tree consistency, not runtime behavior.
