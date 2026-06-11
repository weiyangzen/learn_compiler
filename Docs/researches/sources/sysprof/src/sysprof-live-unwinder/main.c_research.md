# Research: sources/sysprof/src/sysprof-live-unwinder/main.c

Source group: `group-007638-49260108afa0`
Grouped report: `Docs/researches/groups/group-007638-49260108afa0_research.md`

## `sources/sysprof/src/sysprof-live-unwinder/main.c`
- Purpose: standalone translator from live perf-event streams into Sysprof capture records, with optional user-space DWARF unwinding from sampled stacks/registers.
- Important symbols/config:
  - `PerfSource` is a custom `GSource` wrapping one mmap’d perf ring buffer.
  - `handle_event()` translates perf record types into `SysprofLiveUnwinder` calls and capture log events.
  - `perf_source_prepare/check/dispatch/finalize()` implement high-priority event draining with `data_head/data_tail` fences and ring-wrap copying.
  - CLI options: repeated `--perf-fd=FD[:CPU]`, `--capture-fd`, `--event-fd`, `--kallsyms`, `--stack-size`.
- Dependencies: Linux perf ABI, atomics, mmap/rlimit, GLib Unix sources, `sysprof.h`, local live unwinder and perf-event private structs.
- Integration role: helper process used by sysprofd or tests to offload ring-buffer parsing and live unwind work from the controlling process.
- Risks:
  - `PERF_RECORD_MMAP2` build-id formatting uses `&build_id[len*2]` inside the loop, which writes each byte to the same end position instead of `i*2`.
  - parser assumes perf sample layout exactly matches local packed structs and `stack_size`.
  - only sampled events with adequate stack/register payload can benefit from live unwinding.
- Study notes: if no callchain is present, code synthesizes minimal kernel/user context markers so captures still get usable traces.
