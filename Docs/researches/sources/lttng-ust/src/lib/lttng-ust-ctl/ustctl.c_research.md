# Research: sources/lttng-ust/src/lib/lttng-ust-ctl/ustctl.c

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-ctl/ustctl.c`
Primary control library implementation: it speaks the UST socket ABI, manages object handles, creates sessions/channels/events/counters, wraps ring-buffer consumer operations, and exposes registration/notification helpers. Important clusters are socket command helpers (`ustcomm_send_*` / `recv_*` usage), SIGBUS transaction handling for mmapped buffers, consumer structs (`lttng_ust_ctl_consumer_channel/stream/packet`), stalled-subbuffer repair, iterator APIs, and counter/channel/stream object marshaling. Risks/study notes: this file is ABI-dense and concurrency-sensitive, many paths rely on exact reply/socket synchronization, SIGBUS protection is essential around mapped shared memory, object duplication/release must preserve FD ownership carefully, and there is at least one suspicious field use in `lttng_ust_ctl_send_counter_cpu_data_to_ust()` where `counter_channel.shm_fd` is read from a counter-CPU object.
