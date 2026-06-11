# Research: sources/llvm-project/llvm/test/MC/ARM/eh-compact-pr0.s

Source group: `group-006905-e6206250e932`
Grouped report: `Docs/researches/groups/group-006905-e6206250e932_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/eh-compact-pr0.s`
Purpose: validates EHABI compact model 0 encoding in `.ARM.exidx` for simple unwindable functions. Important symbols are `func1` and `func2`, directives `.save`, `.setfp`, and the expected inline words like `80849B80`; integration is unwind opcode packing and relocations to `__aeabi_unwind_cpp_pr0`; risk is raw-byte brittleness.
