# Research: sources/sysprof/src/sysprof-live-unwinder/tests/meson.build

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof-live-unwinder/tests/meson.build`
- Purpose: test build configuration for live-unwinder tests.
- Important configuration:
  - test env enables GLib debug friendliness and memory checks.
  - test binaries compile with assertions/cast checks enabled.
  - `BUILDDIR` is injected as a macro for locating the built helper binary.
  - current logic marks `test-live-unwinder` as `skip: true` on `x86`/`x86_64`.
- Dependencies: `libsysprof_static_dep`, optional polkit agent.
- Integration role: harness around the helper executable and privilege-sensitive perf setup.
- Risks: skip condition is surprising because unwind implementation itself is x86-focused; this effectively disables the visible test on those architectures.
- Study notes: tests are registered only when `skip` is false.
