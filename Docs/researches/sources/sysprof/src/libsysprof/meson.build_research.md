# Research: sources/sysprof/src/libsysprof/meson.build

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/meson.build`
- Purpose: build definition for `libsysprof`, including public/private source partitioning, resources, enums, GIR, pkg-config, and optional feature sources.
- Important symbols/config: `libsysprof_public_sources`, `libsysprof_private_sources`, `libsysprof_resources`, `libsysprof_deps`; optional inclusions keyed on `debuginfod`, `polkit`, `systemd`, and `linux`.
- Dependencies/integration: generates GDBus IPC code, enum headers, compiled resources, static/shared libraries, installs public headers, exposes Meson dependency override, and conditionally enters `tests/`.
- Risks/study notes: source list ordering defines library composition; private header/source visibility matters because `gnu_symbol_visibility: 'hidden'` is enforced, while GIR generation only covers public API plus capture sources.
