# Research: sources/systemtap/stapbpf/bpfinterp.cxx

Source group: `group-007662-631571065ca1`
Grouped report: `Docs/researches/groups/group-007662-631571065ca1_research.md`

## `sources/systemtap/stapbpf/bpfinterp.cxx`
- Purpose: userspace interpreter for SystemTap-generated eBPF bytecode plus handler for perf-transport messages emitted by BPF programs.
- Important symbols/config:
  - Pointer helpers: `as_int()`, `as_ptr()`, `as_str()`.
  - Foreach support: `foreach_state`, `map_get_next_key()`, `foreach_state_*()` implement sorted/descending/value-based iteration that kernel helper APIs do not provide directly.
  - String helpers: `bpf_sprintf()`, `bpf_text_str()`, `bpf_str_concat()`.
  - Aggregate support: `stapbpf_stat_get_percpu()`, `stapbpf_stat_get()`.
  - Transport decoding: `bpf_handle_transport_msg()` handles `STP_*` control/printf/error messages.
  - VM core: `bpf_interpret()` executes BPF opcodes, helper calls, map ops, jumps, stack/register state.
- Dependencies:
  - Internal: `bpfinterp.h`, `libbpf.h`, `../bpf-internal.h`, `../staputil.h`, shared `bpf::globals`.
  - External: Linux BPF instruction ABI and the syscall wrappers in `libbpf.c`.
- Integration role:
  - Executes `stap_begin`, `stap_end`, `stap_error`, and procfs-like probe programs in userspace.
  - Also provides shared logic for transport messages used by both kernel perf-event delivery and userspace execution.
- Risks:
  - `BPF_ALU64|BPF_NEG` and `BPF_ALU|BPF_NEG` negate `sr` instead of the destination register, which does not match BPF unary-neg semantics.
  - `static` `map_values` and `strings` are shared across invocations; this is fragile under concurrency and causes unbounded retained string storage.
  - Many malformed-program cases call `abort()`, so bad bytecode can kill the entire process.
  - `bpf_sprintf()` only handles three explicit args, while `printf` transport elsewhere assumes `BPF_MAXPRINTFARGS == 32`.
- Study notes:
  - `map_get_next_key()` is the most SystemTap-specific logic here; it reconstructs higher-level foreach semantics over raw BPF maps.
  - `bpf_handle_transport_msg()` is the bridge between kernel-side perf events and user-visible output/errors.
