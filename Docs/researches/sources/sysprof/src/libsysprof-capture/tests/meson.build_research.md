# Research: sources/sysprof/src/libsysprof-capture/tests/meson.build

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/tests/meson.build`
- Purpose: Meson test/build manifest for the libsysprof-capture test suite and helper binaries.
- Important symbols/configuration: common env vars (`G_DEBUG=gc-friendly`, `GSETTINGS_BACKEND=memory`, `MALLOC_CHECK_=2`), common compile args enabling debug/asserts, test map `libsysprof_capture_testsuite`, and per-test `skip`/`cpp` flags.
- Dependencies/integration: builds against `gio_dep` and `libsysprof_capture_dep`; registers only non-skipped tests with Meson.
- Risks/study notes: `allocs-by-size`, `cross-thread-frees`, `find-temp-allocs`, and `rewrite-pid` are built but skipped, confirming they are utilities/manual checks rather than CI assertions. The generated `G_TEST_SRCDIR`/`G_TEST_BUILDDIR` env vars support tests that need fixture paths.
