# Research: sources/lttng-ust/src/common/snprintf/mbrtowc_sb.c

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/snprintf/mbrtowc_sb.c`
- Purpose: single-byte `mbrtowc` substitute for the custom formatter.
- Important symbols: `ust_safe_mbrtowc`.
- Dependencies/configuration: ignores `mbstate_t` and treats bytes as direct wchar values.
- Integration role: format-string scanning in `vfprintf.c` uses it to locate `%` safely without libc multibyte complexity.
- Risks: only correct for single-byte encodings; returns `(size_t)-1` when `n == 0`, but otherwise intentionally simplified.
- Study notes: “sb” is literal here: this is not a general multibyte implementation.
