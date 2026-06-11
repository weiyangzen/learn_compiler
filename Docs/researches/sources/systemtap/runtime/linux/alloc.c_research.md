# Research: sources/systemtap/runtime/linux/alloc.c

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/linux/alloc.c`
Kernel allocator layer with kmalloc/vmalloc/percpu/NUMA helpers, optional debug fencing/tracking, optional memory caps, and accounting. It integrates all runtime dynamic allocation in kernel mode. Risks are high because behavior changes materially under `DEBUG_MEM`, `STP_MAXMEMORY`, and sleeping/allocation-context conditions, and because leak/fence tracking itself can perturb runtime behavior.
