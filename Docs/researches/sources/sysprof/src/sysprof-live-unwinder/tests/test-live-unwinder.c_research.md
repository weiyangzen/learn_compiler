# Research: sources/sysprof/src/sysprof-live-unwinder/tests/test-live-unwinder.c

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof-live-unwinder/tests/test-live-unwinder.c`
- Purpose: integration test / exerciser that opens perf streams over D-Bus, spawns `sysprof-live-unwinder`, and waits for translation to finish.
- Important symbols/config:
  - `open_perf_stream()` builds a `perf_event_attr`, tries hardware sampling first, then degrades to `mmap`-without-`mmap2`, then software clock sampling.
  - Uses `org.gnome.Sysprof3.Service.PerfEventOpen` with FD passing.
  - `main_fiber()` assembles child argv/FD mapping, including optional `--kallsyms` and `--stack-size`.
- Dependencies: GIO D-Bus with Unix FD passing, `libdex`, sysprof perf-event helpers, optional polkit agent, Linux perf/x86 register headers.
- Integration role: validates end-to-end cooperation between system service, perf streams, and the unwinder subprocess.
- Risks:
  - test depends on system D-Bus service `org.gnome.Sysprof3`, authorization, and perf permissions, so it is environment-sensitive.
  - it writes to fixed `translated.syscap` in cwd.
- Study notes: not a narrow unit test; it is a privileged integration scenario.
