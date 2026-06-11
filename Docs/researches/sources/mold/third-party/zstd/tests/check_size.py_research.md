# Research: sources/mold/third-party/zstd/tests/check_size.py

Source group: `group-007449-9fb8d7050528`
Grouped report: `Docs/researches/groups/group-007449-9fb8d7050528_research.md`

## `sources/mold/third-party/zstd/tests/check_size.py`
Purpose: fail if a file exceeds a byte-size limit. Key logic: positional args, `os.path.getsize()`, exit nonzero on missing file or oversize. Dependencies: stdlib only. Integration: likely used in packaging or size-regression checks. Risks/study notes: intentionally minimal; no success output and no lower-bound/format validation beyond integer parse.
