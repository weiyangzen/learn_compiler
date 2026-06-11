# Research: sources/systemtap/runtime/linux/regs-ia64.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/regs-ia64.c`
Purpose: IA64-specific register fetch/store support, especially stacked register access through unwind state and BSP calculations. Key symbols/deps: `ia64_stap_get_arbsp()`, `bspcache` macro, `__ia64_fetch_register`, `ia64_fetch_register`, `ia64_store_register`, use of `unw_init_running`, `unw_get_bsp`, `ia64_rse_skip_regs`, `ia64_getreg(_IA64_REG_AR_BSP)`. Integration/risk/study: architecture-specialized backend used by generic register-access code; high risk due to unwinder dependence and IA64 register-stack engine semantics.
