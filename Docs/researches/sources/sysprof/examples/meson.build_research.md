# Research: sources/sysprof/examples/meson.build

Source group: `group-007631-d4d1a96a12cb`
Grouped report: `Docs/researches/groups/group-007631-d4d1a96a12cb_research.md`

## `sources/sysprof/examples/meson.build`
- Purpose: builds the sample tracing application.
- Key symbols/config: executable `example-app` from `app.c`; depends on `glib-2.0` and `libsysprof_capture_dep`.
- Dependencies/integration: only included when the `examples` option is enabled at top level.
- Risks/study notes: simple integration check that the static capture library is consumable by external programs.
