# Research: sources/perfetto/gn/pkg-config_wrapper.py

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/pkg-config_wrapper.py`
Small Python wrapper that runs `pkg-config --cflags/--libs`, parses results with `shlex.split`, and emits normalized JSON fields for GN consumption (`cflags`, `libs`, `lib_dirs`, `ldflags`). It is used by `pkg_config.gni` to bridge system package metadata into GN configs. Risk is intentionally narrow parsing: only plain module names are supported, not extra arbitrary flags.
