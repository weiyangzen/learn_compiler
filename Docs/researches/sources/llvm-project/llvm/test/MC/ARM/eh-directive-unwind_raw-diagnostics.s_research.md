# Research: sources/llvm-project/llvm/test/MC/ARM/eh-directive-unwind_raw-diagnostics.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-directive-unwind_raw-diagnostics.s`
Purpose: validates `.unwind_raw` syntax/semantic errors: missing `.fnstart`, missing args, nonconstant offsets/opcodes, missing comma, and opcode range checks. Important symbols are `save`, `check_arguments`, `check_stack_offset`, `comma_check`, `require_opcode*`, and `check_opcode_range`; integration is raw-opcode injection frontend validation; risk is precise diagnostic wording.
