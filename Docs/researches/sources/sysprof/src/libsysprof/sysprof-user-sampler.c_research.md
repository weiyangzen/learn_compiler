# Research: sources/sysprof/src/libsysprof/sysprof-user-sampler.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof-user-sampler.c`
- Large `SysprofInstrument` implementing per-CPU user-space stack sampling via perf events, a system D-Bus service (`org.gnome.Sysprof3`), and an unwinder service.
- Important symbols/configuration: `SYSPROF_ARCH_PREFERRED_REGS`, `N_WAKEUP_EVENTS`, `_perf_event_open()` fallback sequence (mmap2 off, then software clock), async fibers for prepare/record, `eventfd`, pipe-based capture FD pair, and per-CPU `perf_fds`.
- Integration role: prepares perf streams and unwinder plumbing, then records by attaching `sysprof_muxer_source` and toggling perf IOCTL enable/disable around the capture lifetime.
- Risks/study notes: heavily Linux- and privilege-dependent; failure paths usually emit recording diagnostics instead of hard failing; sampler requires page-size-aligned `stack_size`; correctness depends on external D-Bus unwinder/service contracts.
