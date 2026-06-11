# Research: sources/pkg-config/glib/glib/gen-iswide-table.py

Source group: `group-007613-9656a14f8ff2`
Grouped report: `Docs/researches/groups/group-007613-9656a14f8ff2_research.md`

## `sources/pkg-config/glib/glib/gen-iswide-table.py`
- Purpose: generator script that reads Unicode width-property data from `stdin` and emits interval tables for `g_unichar_iswide()` and `g_unichar_iswide_cjk()`.
- Important symbols/config: width buckets `W['A']`, `W['W']`, and `W['F'] = W['W']` intentionally merge fullwidth into wide; `write_intervals()` sorts codepoints and compresses adjacent runs into `{start,end}` pairs.
- Dependencies/integration: pure Python script, using only `sys`; output is plain text intended to be pasted into/generated for GLib Unicode tables.
- Risks: Python 2 print syntax makes it version-sensitive; it expands every codepoint in a range into memory before recompressing, which is simple but not optimal.
- Study notes: ambiguous-width (`A`) data is emitted for the CJK-specific table, while wide/fullwidth become the base “wide” table.
