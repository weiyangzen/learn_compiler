# Research: sources/systemtap/runtime/linux/perf_probe_handler_nmi.c

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/perf_probe_handler_nmi.c`
Purpose: detects older perf overflow callback signature including `int nmi`. Key symbols/deps: static `enter_perf_probe(struct perf_event *, int nmi, struct perf_sample_data *, struct pt_regs *)`, exported as `perf_overflow_handler_t callback`. Integration/risk/study: callback ABI probe.
