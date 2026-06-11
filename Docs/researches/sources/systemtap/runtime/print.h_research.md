# Research: sources/systemtap/runtime/print.h

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/print.h`
Common print API declaration header for the runtime log buffer and flush path. Important symbols are lock helpers (`_stp_print_trylock_irqsave`, `_stp_print_unlock_irqrestore`), lifecycle (`_stp_print_init`, `_stp_print_cleanup`), buffer reservation, and emitters (`_stp_printf`, `_stp_print`, `_stp_print_flush`), plus `vsprintf.h`. Integration-wise, many runtime subsystems assume this API exists and that printing happens with IRQs disabled; main risk is that these are only prototypes, so correctness depends on the platform-specific `print.c`.
