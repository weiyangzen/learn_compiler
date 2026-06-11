# Research: sources/lttng-modules/include/instrumentation/events/rpc.h

Source group: `group-007297-2c226a9bd1d3`
Grouped report: `Docs/researches/groups/group-007297-2c226a9bd1d3_research.md`

## `sources/lttng-modules/include/instrumentation/events/rpc.h`
- Purpose: exposes SUNRPC task/client tracing across kernel-version-specific ABI changes.
- Important symbols: helper `lttng_get_clid()`, event classes `rpc_task_status`, `rpc_task_running`, `rpc_task_queued`, and events `rpc_call_status`, `rpc_bind_status`, `rpc_connect_status`, `rpc_task_begin`, `rpc_task_sleep`, `rpc_task_wakeup`.
- Version/config logic: signatures flip between `struct rpc_task *` and `const struct rpc_task *`; `rpc_connect_status` changes shape across `<4.17`, `4.17+`, and `5.0+`; queued/running events also change before/after `4.17`.
- Dependencies: `linux/sunrpc/sched.h`, `linux/sunrpc/clnt.h`, kernel version macros, `rpc_qname(q)`, task fields like `tk_pid`, `tk_status`, `tk_runstate`, `tk_flags`, `tk_timeout`.
- Integration role: keeps LTTng probe ABI aligned with upstream RPC tracepoint prototypes while normalizing output fields like `client_id` through `lttng_get_clid()`.
- Risks/study notes: heavy compile-time branching means kernel backport ranges matter; `lttng_get_clid()` treats missing clients as `-1`, so negative IDs are overloaded as error/missing state.
