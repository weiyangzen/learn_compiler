# Research: sources/perfetto/include/perfetto/ext/base/container_annotations.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/ext/base/container_annotations.h`
- Defines ASAN contiguous-container annotation macros that become real sanitizer calls only under non-Windows address-sanitized builds, and otherwise no-op.
- Integration is diagnostic hardening for custom containers. Risk is platform/toolchain divergence: annotations intentionally disappear on unsupported or uninstrumented builds.
