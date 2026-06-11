# Research: sources/sysprof/src/sysprofd/ipc-unwinder-impl.c

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprofd/ipc-unwinder-impl.c`
- Purpose: D-Bus service that spawns `sysprof-live-unwinder`, wiring caller-supplied perf/event/capture FDs into the subprocess.
- Important symbols/configuration: `ipc_unwinder_impl_handle_unwind()` validates `stack_size`, consumes FD handles from `GUnixFDList`, assigns child FDs starting at 3, and spawns `PACKAGE_LIBEXECDIR "/sysprof-live-unwinder"` with `--stack-size`, `--event-fd`, `--perf-fd`, and `--capture-fd` arguments.
- Dependencies/integration: generated `IpcUnwinderSkeleton`, Polkit auth on the same `org.gnome.sysprof3.profile` action, GLib subprocess APIs, Unix FD passing.
- Risks/study notes: implementation is fire-and-forget after spawn, only logging on subprocess exit; unlike the other services it emits no visible activity signal, so daemon lifetime management depends on outer code; `stack_size` must be a multiple of page size, reflecting low-level unwinder buffer assumptions.
