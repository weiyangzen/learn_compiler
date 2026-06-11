# Research: sources/sysprof/src/libsysprof-capture/meson.build

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/src/libsysprof-capture/meson.build`
- Purpose: builds the static `libsysprof-capture` library, installs headers/version header, and exposes a Meson dependency for consumers.
- Key symbols/config: static library name includes API version (`sysprof-capture-4`), sources include capture core plus `mapped-ring-buffer.c`, hidden symbol visibility, PIC enabled, optional `-Wl,-z,nodelete`, optional static installation and pkg-config generation.
- Dependencies/integration: depends on threads; exports `libsysprof_capture_dep` with `link_whole`; conditionally enters tests subdir.
- Risks/study notes: designed for embedding as a static library from tooling, which explains the separate API version policy and hidden-visibility build.
