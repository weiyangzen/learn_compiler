# Research: sources/systemtap/scripts/kprobes_test/readelf.py

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/scripts/kprobes_test/readelf.py`
- Purpose: derives a probeable kernel-function list from `vmlinux` symbols while excluding symbols in the reserved `__kprobes_text` range.
- Important symbols/configuration: runs `eu-readelf --symbols`, parses FUNC and NOTYPE lines, records `__kprobes_text_start/end`, deletes symbols inside that range, and writes names to `probes_all`.
- Dependencies: Python 2, `eu-readelf`, debug `vmlinux` package, and config paths.
- Integration role: offline preprocessing step to seed the kprobes test harness with candidate functions.
- Risks/study notes: depends on exact readelf output regexes and presence of debug symbols; failure to find `__kprobes_text_*` aborts generation.
