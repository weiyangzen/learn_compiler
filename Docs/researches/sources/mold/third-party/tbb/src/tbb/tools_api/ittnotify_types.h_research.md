# Research: sources/mold/third-party/tbb/src/tbb/tools_api/ittnotify_types.h

Source group: `group-007409-6937cf29b848`
Grouped report: `Docs/researches/groups/group-007409-6937cf29b848_research.md`

## `sources/mold/third-party/tbb/src/tbb/tools_api/ittnotify_types.h`
Defines ITT feature-group bitmasks and the helper macro that materializes the string-to-group lookup table.

- Important symbols/configuration: `__itt_group_id` enum assigns bit positions for `legacy`, `control`, `thread`, `mark`, `sync`, `counter`, `frame`, `heap`, `structure`, `module`, etc.; `ITT_GROUP_LIST(varname)` expands to a static array mapping names like `"control"` to IDs.
- Dependencies: standalone except for pack pragmas; consumed by the static loader when parsing `INTEL_ITTNOTIFY_GROUPS`.
- Integration role: provides the feature-selection vocabulary used both by environment configuration and by per-symbol group tagging in `ittnotify_static.h`.
- Risks: `__itt_group_all = -1` assumes signed bitmask semantics; splitter sentinels (`__itt_group_splitter_min/max`) are used as range markers elsewhere, so reordering values would be dangerous.
- Study notes: map these IDs directly to the `group` column in the stub table and to `__itt_get_groups()` in `ittnotify_static.c`.
