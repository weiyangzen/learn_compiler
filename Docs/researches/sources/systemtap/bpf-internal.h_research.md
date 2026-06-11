# Research: sources/systemtap/bpf-internal.h

Source group: `group-007644-36f965a76175`
Grouped report: `Docs/researches/groups/group-007644-36f965a76175_research.md`

## `sources/systemtap/bpf-internal.h`
- Central internal header for SystemTap’s BPF translator/optimizer IR, plus metadata structures shared with the loader/runtime side.
- Important symbols/configuration:
  - `enum bpf_target` distinguishes kernel verifier-constrained BPF from the user-space interpreter.
  - Hard-coded limits: stack sizes, string lengths, key lengths, map entry counts, printf arg caps.
  - IR model: `value`, `insn`, `edge`, `block`, `insn_inserter` variants, `program`.
  - Opcode/helper lookup API and pseudo-helper IDs (`__STAPBPF_FUNC_MAPPER`, negative `BPF_FUNC_*` values).
  - `globals` and nested structures for map layout, aggregate stats serialization, foreach metadata, perf-event transport enums, and string interning.
- Dependencies:
  - Linux UAPI `linux/bpf.h`.
  - Local AST/types from `staptree.h`.
  - Forward declarations for session/probe/variable classes.
- Integration role: this header is the contract between BPF translation, optimization, serialization, and parts of the userspace helper/runtime ABI.
- Risks:
  - Many limits are compile-time constants; changing them affects verifier behavior, stack layout, map sizing, and `.bo` compatibility.
  - Negative pseudo-helper IDs are cast to `bpf_func_id`; this depends on consumers treating helper IDs as signed-capable integral values.
  - Comments promise IMM interning, but the visible implementation in `bpf-base.cxx` only interns strings.
  - `max_regno = BPF_MAXINSNS` ties virtual-register namespace to the kernel instruction-count macro.
- Study notes: start with `value`/`insn`/`program`, then read `globals`; they serve different layers but share this file because both are BPF-backend internals.
