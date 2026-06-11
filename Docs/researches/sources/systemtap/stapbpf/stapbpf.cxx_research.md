# Research: sources/systemtap/stapbpf/stapbpf.cxx

Source group: `group-007662-631571065ca1`
Grouped report: `Docs/researches/groups/group-007662-631571065ca1_research.md`

## `sources/systemtap/stapbpf/stapbpf.cxx`
- Purpose: SystemTap BPF loader/runner. It loads `.bo` ELF files, creates maps, relocates map references, loads BPF programs, registers kernel/user probes, processes perf transport output, runs begin/end/error programs, and manages procfs-like probes.
- Important symbols/config:
  - Global runtime state: `map_attrs`, `map_fds`, `prog_fds`, `perf_fds`, `cpu_online`, `perf_headers`, `transport_contexts`, `interned_strings`, `aggregates`, `foreach_loop_info`, `group_fd`, `default_cpu`, `error`.
  - ELF loading path: `load_bpf_file()` identifies special sections (`license`, `version`, `maps`, `stap_begin`, `stap_end`, `stap_error`, interned strings, aggregates, foreach metadata, procfs probes, probe sections).
  - Map/program handling: `instantiate_maps()`, `prog_relocate()`, `prog_load()`.
  - Probe registration families: `register_kprobes()`, `register_uprobes()`, `register_tracepoints()`, `register_raw_tracepoints()`, `register_timers()`, `register_perf()`, plus matching unregister helpers.
  - Transport/output path: `init_internal_globals()`, `init_perf_transport()`, `perf_event_loop()`, `perf_event_handle()`.
  - Procfs-like probes: `procfs_spawn()`, `procfs_read_event_loop()`, `procfs_write_event_loop()`, `procfs_cleanup()`.
  - CLI: `-v`, `-w`, `-V`, `-h`, `-c`, `-x`, `-o`.
- Dependencies:
  - Internal: `bpfinterp.h`, `../staputil.h`, shared `../bpf-internal.h`, `../bpf-shared-globals.h`, `../staprun/start_cmd.c` symbols.
  - External: libelf, Linux debugfs tracing interfaces, perf_event, BPF syscalls, pthreads/threads.
- Integration role:
  - Runtime endpoint for translator-generated `.bo` artifacts; this is the executable that turns ELF sections into live probes and output streams.
- Risks:
  - `kprobe_collect_from_syms()` computes `nsyms` from `sym_data->d_type` instead of `d_size`; symbol-table walking is likely broken.
  - Signal handlers call substantial non-async-signal-safe code (`bpf_update_elem`, `fatal` paths).
  - `-w` toggles `warnings`, but no visible code consumes it here.
  - Perf transport resources are created (`perf_fds`, `mmap`) but no visible teardown closes/unmaps them.
  - `procfs_cleanup()` is both registered with `atexit()` and called explicitly during shutdown, so cleanup can run twice.
  - Procfs read loop busy-spins on reopen to detect reader closure.
- Study notes:
  - The ELF section naming convention is the core runtime ABI; understanding `load_bpf_file()` is key.
  - `instantiate_maps()` rewrites `BPF_MAP_TYPE_PERF_EVENT_ARRAY` sizing at runtime to match discovered CPUs, which explains why some translator placeholders are resolved late.
  - Begin probes run before perf transport is enabled; only after they finish does the main perf listener thread start and probe group get enabled.
