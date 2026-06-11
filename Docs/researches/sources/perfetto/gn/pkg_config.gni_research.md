# Research: sources/perfetto/gn/pkg_config.gni

Source group: `group-007460-516e89ee64dd`
Grouped report: `Docs/researches/groups/group-007460-516e89ee64dd_research.md`

## `sources/perfetto/gn/pkg_config.gni`
GN template `pkg_config` that conditionally invokes `pkg-config_wrapper.py` and maps its JSON output into config fields, choosing `host_pkg_config` or `pkg_config` based on toolchain. It only does work when `perfetto_use_pkgconfig` is enabled; otherwise it becomes a no-op. Integration role is system-library discovery for CrOS/system builds; study note: its behavior is gated by `perfetto.gni` assertions requiring system protobuf when pkg-config is used.
