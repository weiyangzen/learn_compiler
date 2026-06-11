# Research: sources/sysprof/src/libsysprof/sysprof-document-overlay.c

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-overlay.c`
Frame subtype for overlay mappings with `layer`, `source`, and `destination`. The destination path is located by skipping `src_len + 1` bytes past the first string, so correctness depends on the embedded length matching the binary payload; only the final C-string access is bounds-checked.
