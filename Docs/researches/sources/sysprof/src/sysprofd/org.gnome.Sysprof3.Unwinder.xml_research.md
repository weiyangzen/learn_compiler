# Research: sources/sysprof/src/sysprofd/org.gnome.Sysprof3.Unwinder.xml

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprofd/org.gnome.Sysprof3.Unwinder.xml`
- Purpose: D-Bus ABI for starting live stack unwinding from perf streams.
- Important symbols/configuration: `Unwind(stack_size, perf_fds, event_fd, capture_fd)` with Unix FD passing; `perf_fds` is `a(hi)` mapping fd handles to CPU numbers.
- Dependencies/integration: code-generated into `IpcUnwinder*` types and implemented by `ipc-unwinder-impl.c`.
- Risks/study notes: the comment labels `capture_fd` as “(out)” but the actual argument direction is `in`; the method contract is therefore clearer in the signature than in the prose.
