# Research: sources/sysprof/src/libsysprof/sysprof-podman.c

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-podman.c`
Purpose: snapshots current-user Podman metadata JSON and resolves a container to overlay `diff` directories for its writable layer plus parent/image ancestry. Important symbols/config: three `JsonParser` instances, `load_*()` helpers, `find_image_layer()`, `find_parent_layer()`, `get_layer_dir()`, and `sysprof_podman_get_layers()`. Dependencies: json-glib and Podman storage JSON file conventions. Integration: likely feeds overlay mount translation for containerized workloads. Risks/study notes: JSON load errors are ignored; returned layer order is hash-table key order, not ancestry order; code intentionally hardcodes `~/.local/share/containers/.../overlay/.../diff` instead of using XDG for the final layer path.
