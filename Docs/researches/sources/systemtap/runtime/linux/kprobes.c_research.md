# Research: sources/systemtap/runtime/linux/kprobes.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/kprobes.c`
Purpose: main compatibility and lifecycle layer for kprobes/kretprobes. Key symbols/deps: `struct stap_kprobe`, `struct stap_kprobe_probe`, address relocation via `_stp_kmodule_relocate()`, symbolic resolution using `kallsyms_on_each_symbol`/`module_kallsyms_on_each_symbol`, register/unregister helpers, batch unregister with `unregister_kprobes/unregister_kretprobes`, conditional enable/disable for on-the-fly probes, and symbol callback plumbing. Integration/risk/study: core probe registration engine; study the interaction between autoconf macros, symbol-name fallback, pre-3.11 `symbol_name` string duplication workaround, missed-hit accounting, and module load/unload refresh behavior.
