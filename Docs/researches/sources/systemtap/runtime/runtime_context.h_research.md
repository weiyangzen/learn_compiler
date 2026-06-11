# Research: sources/systemtap/runtime/runtime_context.h

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/runtime_context.h`
Late-include header for code that must appear after the runtime `context` struct definition. It includes environment-specific `runtime_context.h`, then forcibly includes `print.c` before `io.c`, with an explicit ordering comment. Integration role is translation-unit assembly rather than normal API definition; risk is strong include-order dependence and unusual `.c`-from-header composition.
