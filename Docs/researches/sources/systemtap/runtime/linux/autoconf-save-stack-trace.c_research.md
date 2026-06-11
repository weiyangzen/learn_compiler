# Research: sources/systemtap/runtime/linux/autoconf-save-stack-trace.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/autoconf-save-stack-trace.c`
Purpose: detects the alternate `dump_trace()` signature that includes an extra zero argument before `&print_stack_ops`. Key symbols/deps: same stack-trace setup as the previous file. Integration/risk/study: paired mutually exclusive probe for unwind compatibility.
