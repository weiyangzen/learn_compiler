# Research: sources/sysprof/src/libsysprof/sysprof-podman-private.h

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-podman-private.h`
Purpose: opaque helper API for resolving Podman storage layers. Important symbols: snapshot constructor, `sysprof_podman_get_layers()`, and free function. Dependencies: GLib only at header level. Integration: used to map container image/container layers to host directories for path resolution. Study note: lifecycle is manual, with an autoptr cleanup helper.
