# Research: sources/systemtap/runtime/stack.c

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/stack.c`
Core stack-trace subsystem covering kernel/user unwinding, fallback stacktrace APIs, caching, and stringification helpers. Important pieces are `_stp_init_stack`, `_stp_stack_print_fallback`, `_stp_get_uregs`, `_stp_stack_{kernel,user}_{get,print,sprint}`, per-context unwind caches (`uwcache_*`), architecture includes (`stack-*.c`), and optional DWARF-based `unwind()` logic guarded by many `STAPCONF_*`/`STP_USE_DWARF_UNWINDER` macros. It depends on `sym.c`, `regs.h`, kernel stacktrace/unwind APIs, probe type enums, and context structure details; integration role is translating raw probe register state into kernel and user backtraces. Risks: very high configuration complexity, mixed precise/inexact fallback behavior, cache invalidation subtleties when recovering user regs from kernel unwinds, and architecture-specific gaps when DWARF unwinding is unavailable.
