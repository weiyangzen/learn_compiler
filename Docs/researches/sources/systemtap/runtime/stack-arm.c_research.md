# Research: sources/systemtap/runtime/stack-arm.c

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/stack-arm.c`
ARM-specific kernel stack printer that reconstructs call sites from frame-pointer chains and a runtime-measured `STR pc` offset. Key symbols are `find_str_pc_offset()` and `__stp_stack_print`, which inspect saved frame layout and adjust for prologue patterns like `stmfd sp!, {..., fp, ip, lr, pc}`. Integration role is the non-DWARF fallback/backtrace path for ARM; risks are dependence on `CONFIG_FRAME_POINTER`, fragile instruction-pattern heuristics, and architectural assumptions about prologue forms.
