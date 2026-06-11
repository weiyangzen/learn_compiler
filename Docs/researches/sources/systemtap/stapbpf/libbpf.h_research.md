# Research: sources/systemtap/stapbpf/libbpf.h

Source group: `group-007662-631571065ca1`
Grouped report: `Docs/researches/groups/group-007662-631571065ca1_research.md`

## `sources/systemtap/stapbpf/libbpf.h`
- Purpose: public header for the local mini-libbpf layer.
- Important symbols/config:
  - Declares BPF map/object/program helpers and `perf_event_open`.
  - Defines `LOG_BUF_SIZE` and exposes `bpf_log_buf`.
  - Defines `struct bpf_map_def`, which is the ELF-side ABI used by `stapbpf` loader and generated `.bo` files.
  - Defines `enum bpf_perf_event_ret` and callback type for `bpf_perf_event_read_simple()`.
- Dependencies:
  - Requires kernel BPF types such as `enum bpf_map_type`/`enum bpf_prog_type`.
- Integration role:
  - Central ABI header shared by the loader/runtime/interpreter for map metadata and helper entry points.
- Risks:
  - Like `bpfinterp.h`, it depends on outside includes for some standard types.
- Study notes:
  - `bpf_map_def` is the loader-visible schema for the ELF `maps` section.
