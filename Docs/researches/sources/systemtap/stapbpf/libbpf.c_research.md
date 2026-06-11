# Research: sources/systemtap/stapbpf/libbpf.c

Source group: `group-007662-631571065ca1`
Grouped report: `Docs/researches/groups/group-007662-631571065ca1_research.md`

## `sources/systemtap/stapbpf/libbpf.c`
- Purpose: minimal local BPF syscall wrapper library plus a simple perf ring-buffer reader.
- Important symbols/config:
  - Syscall wrappers: `bpf_create_map`, `bpf_update_elem`, `bpf_lookup_elem`, `bpf_delete_elem`, `bpf_get_next_key`, `bpf_prog_load`, `bpf_obj_pin`, `bpf_obj_get`, `perf_event_open`.
  - Debug support: global `bpf_log_buf`, external `verbose`, retry-on-failure verifier logging in `bpf_prog_load()`.
  - Perf reader: `bpf_perf_event_read_simple()` with ring-buffer head/tail helpers.
  - Networking helper: `open_raw_sock()`.
- Dependencies:
  - Linux syscall numbers/headers, perf_event ABI, raw sockets.
- Integration role:
  - Low-level ABI bridge used by `stapbpf.cxx` and `bpfinterp.cxx`.
- Risks:
  - `bpf_create_map()` accepts `flags` but never writes `attr.map_flags`; map flag requests are silently ignored.
  - Fallback `__NR_bpf` coverage is hardcoded to a few architectures.
  - GNU-C-style pointer arithmetic on `void*` in the perf reader is compiler-extension-dependent.
- Study notes:
  - `bpf_prog_load()`’s retry path is important: it auto-enables verifier logging on first failure even when `verbose == 0`.
