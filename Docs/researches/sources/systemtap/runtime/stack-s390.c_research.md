# Research: sources/systemtap/runtime/stack-s390.c

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/stack-s390.c`
s390-specific stack walker that follows backchains through `struct stack_frame`, detects interrupt frames, and prints IP/SP pairs when verbose. Important symbols are `__stp_show_stack`, `__stp_stack_print`, `PSW_ADDR_INSN`, `S390_lowcore` / `get_lowcore()`, and async/thread stack bounds. Integration role is architecture fallback stack unwinding when generic/DWARF paths are not used; risks are manual stack-bound reasoning, comments noting some code is untested, and dependence on kernel lowcore layout compatibility.
