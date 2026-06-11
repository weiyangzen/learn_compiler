# Research: sources/systemtap/runtime/unwind/unwind.h

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/runtime/unwind/unwind.h`
- Purpose: shared DWARF unwinder definitions, architecture dispatch, LEB128 decoding, encoded-pointer decoding, opcode constants, and unwind state structures.
- Important symbols: architecture include selection by preprocessor; `get_uleb128()`/`get_sleb128()`; `read_ptr_sect()` and `read_pointer()` for DW_EH pointer encodings; `reg_info[]` derived from `UNW_REGISTER_INFO`; CFI and DWARF expression opcode constants; `unwind_item`, `unwind_reg_state`, `uw_state`, `stp_unwind_context`, and `stp_unwind_cache`.
- Dependencies/config: active only when `STP_USE_DWARF_UNWINDER` or `STP_NEED_LINE_DATA`; depends on architecture headers to define register layouts/macros.
- Integration role: central contract between generic unwinder logic and per-architecture register descriptions.
- Risks/study notes: pointer decoding has special compat-task logic for 32-on-64 and table-size quirks; this header mixes parser logic and data definitions, so ABI mistakes propagate widely.
