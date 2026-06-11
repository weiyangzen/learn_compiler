# Research: sources/perfetto/src/trace_processor/plugins/etm_iterate_range/etm_iterate_range_vtable.cc

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/etm_iterate_range/etm_iterate_range_vtable.cc`
Implements eponymous-only virtual table `__intrinsic_etm_iterate_instruction_range`, taking a hidden `instruction_range` pointer and decoding each instruction into address/opcode/branch metadata using `TrcIDecode`. Key pieces are `IntructionCursor` state (`ptr_`, `end_`, `ocsd_instr_info`), `BestIndex` requiring equality on the hidden pointer column, and `orderByConsumed` for ascending `instruction_index`; risks are the typoed class name `IntructionCursor`, silent pointer-based coupling to ETM decode output, and no explicit error propagation from `Filter` back to caller.
