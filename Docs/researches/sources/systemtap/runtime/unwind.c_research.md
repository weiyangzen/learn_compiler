# Research: sources/systemtap/runtime/unwind.c

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/runtime/unwind.c`
- Purpose: DWARF-based stack unwinder for kernel and userspace frames, including CIE/FDE parsing, CFI execution, DWARF expression evaluation, and module/section relocation adjustment.
- Important symbols: `is_fde()`, `cie_for_fde()`, `parse_fde_cie()` validate and decode unwind records; `processCFI()` interprets DW_CFA opcodes into register/CFA rules; `compute_expr()` evaluates DWARF expressions with a bounded stack; `adjustStartLoc()` relocates decoded addresses for kernel, modules, eh_frame, and userspace mappings; `_stp_search_unwind_hdr()` binary-searches unwind headers; `unwind_frame()` applies one frame step; `unwind()` resolves module/section ownership and tries `.debug_frame` then `.eh_frame`.
- Dependencies/config: built on `unwind/unwind.h`, symbol/module lookup helpers, user/kernel nofault deref helpers, VMA mapping, and architecture-specific register mappings.
- Integration role: core runtime backtrace engine used when DWARF unwinding or line-data lookup is enabled.
- Risks/study notes: this code is heavily defensive but still trusts translator-generated unwind metadata and runtime module maps; compat-task handling for 32-on-64 is pervasive; several sanity checks return generic `-EIO`, so failure modes are intentionally conservative.
