# Research: sources/lttng-tools/tests/utils/extract_ctf_2_prop.py

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/utils/extract_ctf_2_prop.py`
- Purpose: command-line utility to extract a nested property from CTF 2 JSON Text Sequence metadata fragments.
- Important symbols: `extract_prop(metadata_path, fragment_type, prop_path)`, fragment splitting on `0x1e`, path navigation across dicts/lists, `_main()` CLI.
- Dependencies: standard `json` and `sys`; explicitly keeps compatibility with older Python 3.5 by manual bytes decoding.
- Integration role: test/helper script for property assertions over generated metadata without needing a full parser pipeline.
- Risks/study notes: returns all matches across fragments, prints each on its own line, and exits `1` when no values are found. Path traversal is forgiving and silently skips mismatches by yielding `None`.
