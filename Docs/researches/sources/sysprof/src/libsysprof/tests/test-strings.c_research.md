# Research: sources/sysprof/src/libsysprof/tests/test-strings.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/test-strings.c`
- Minimal GLib test for the internal `SysprofStrings` intern table.
- Important behavior: repeated `sysprof_strings_get()` calls with same text are exercised under `g_ref_string_release()` ownership discipline.
- Study note: active in Meson, so this is one of the few tests expected to run in CI from this manifest slice.
