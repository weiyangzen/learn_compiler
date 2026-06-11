# Research: sources/systemtap/runtime/sym.h

Source group: `group-007659-c4991542184f`
Grouped report: `Docs/researches/groups/group-007659-c4991542184f_research.md`

## `sources/systemtap/runtime/sym.h`
- Purpose: declarations and data structures for symbol/module metadata and address-formatting flags.
- Important symbols/config:
  - Output flags: `_STP_SYM_*` and canned combinations `_STP_SYM_NONE`, `_STP_SYM_BRIEF`, `_STP_SYM_FULL`, `_STP_SYM_FULLER`, `_STP_SYM_SIMPLE`, `_STP_SYM_DATA`.
  - DWARF opcode constants gated by `STP_NEED_LINE_DATA`.
  - Metadata structs: `_stp_symbol`, `_stp_section`, `_stp_module`.
  - External translator-generated metadata: `_stp_modules[]`, `_stp_num_modules`, `_stp_kretprobe_trampoline`.
  - Relocation helper declarations and optional self-module unwind/line tables.
- Dependencies: kernel integer/types/macros transitively via includers; paired implementation is [`sym.c`](sources/systemtap/runtime/sym.c).
- Integration role: defines the in-memory schema used by generated stap symbol tables and consumed by runtime lookup/unwind code.
- Risks:
  - `_stp_module` aggregates many optional payloads (`debug_frame`, `eh_frame`, `debug_line`, build-id state), so correctness depends on translator/runtime agreement.
  - Some declarations are conditional on build features; mismatched translator/runtime feature sets would break consumers.
- Study notes: treat this as the schema layer for translator-emitted symbol data.
