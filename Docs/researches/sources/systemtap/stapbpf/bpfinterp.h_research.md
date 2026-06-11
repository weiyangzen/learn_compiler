# Research: sources/systemtap/stapbpf/bpfinterp.h

Source group: `group-007662-631571065ca1`
Grouped report: `Docs/researches/groups/group-007662-631571065ca1_research.md`

## `sources/systemtap/stapbpf/bpfinterp.h`
- Purpose: shared interpreter/transport declarations and the `bpf_transport_context` state carrier.
- Important symbols/config:
  - `struct bpf_transport_context` bundles CPU/PMU identity, map metadata/fds, output stream, interned strings, aggregates, foreach metadata, procfs scratch state, in-progress `printf` state, and hard-error signaling.
  - Declares `bpf_handle_transport_msg()` and `bpf_interpret()`.
  - Exposes `target_pid` for helper access (`bpf_get_target()` in the interpreter).
- Dependencies:
  - Includes Linux BPF ABI, `libbpf.h`, and `../bpf-internal.h`.
  - Uses STL types (`vector`, `string`, `unordered_map`, `queue`) and `FILE*`.
- Integration role:
  - This is the contract between `stapbpf.cxx` runtime orchestration and `bpfinterp.cxx` execution.
- Risks:
  - The header relies on transitive inclusion for several STL/C stdio declarations; it is not self-contained.
  - `procfs_msg` is mutable shared state whose safety depends on external locking discipline.
- Study notes:
  - The constructor shows the minimum global runtime state the interpreter expects to exist before any userspace program runs.
