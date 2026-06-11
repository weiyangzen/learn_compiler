# Research: sources/lttng-modules/src/probes/lttng-probe-dma-fence.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-dma-fence.c`
DMA-fence probe module. Minimal tracepoint-instantiation wrapper around `trace/events/dma_fence.h`.

Dependencies and integration:
Built only when `CONFIG_DMA_SHARED_BUFFER` is set and the kernel version check in `Kbuild` passes.

Risks/study notes:
No custom runtime behavior.
