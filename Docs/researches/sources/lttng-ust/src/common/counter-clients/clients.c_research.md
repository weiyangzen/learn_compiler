# Research: sources/lttng-ust/src/common/counter-clients/clients.c

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/counter-clients/clients.c`
Purpose: initialize and tear down built-in counter transport clients. It currently wires only the per-CPU modular 32-bit and 64-bit implementations, in symmetrical init/exit order. Integration role is registration bootstrap for counter backends during library startup/shutdown. Study note: client availability is compile-time fixed here.
