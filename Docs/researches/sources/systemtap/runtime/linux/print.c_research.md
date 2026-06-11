# Research: sources/systemtap/runtime/linux/print.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/print.c`
Purpose: implements the per-CPU print buffer, flushing, reservation, and formatted/binary output path used by probes. Key symbols/deps: `struct _stp_log`, `_stp_log_pcpu`, `_stp_print_trylock_irqsave()` with IRQ disable and NMI reentrancy handling, `_stp_print_init/cleanup/flush`, `_stp_reserve_bytes`, `_stp_print_binary`, `_stp_printf`, `_stp_print`, `_stp_print_char`, `_stp_print_kernel_info`. Integration/risk/study: this is the runtime’s high-throughput transport-facing output buffer; the important study area is synchronization under probe/NMI context and the assumption that only initially online CPUs get backing buffers.
