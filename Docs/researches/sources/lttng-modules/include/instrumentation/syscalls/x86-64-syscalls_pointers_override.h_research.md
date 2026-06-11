# Research: sources/lttng-modules/include/instrumentation/syscalls/x86-64-syscalls_pointers_override.h

Source group: `group-007303-6761360bc27f`
Grouped report: `Docs/researches/groups/group-007303-6761360bc27f_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/x86-64-syscalls_pointers_override.h`
- Hand-written overrides for syscalls whose default pointer-only encoding is insufficient, especially socket address syscalls and `pipe`.
- `OVERRIDE_64_connect` uses `SC_LTTNG_TRACEPOINT_EVENT_CODE` with `TP_locvar` scratch fields and `TP_code_pre` no-fault user memory reads to decode `sa_family`, IPv4/IPv6 address bytes, and network-order port. It emits both the raw pointer and decoded endpoint fields.
- `LTTNG_SYSCALL_ACCEPT_locvar` and `LTTNG_SYSCALL_ACCEPT_code_pre` factor shared logic for `accept` and `accept4`, including reading `upeer_addrlen` from userspace and decoding returned sockaddr contents when large enough.
- `OVERRIDE_64_pipe` changes the default `int *` output to `ctf_user_array(int, fildes, fildes, 2)`, so the trace contains both pipe fds rather than just the pointer value.
- In the `CREATE_SYSCALL_TABLE` branch it overrides a small set of table entries (`clone`, `execve`, `getcpu`), using the same `TRACE_SYSCALL_TABLE` format as the generated file.
- Risks/study notes: the code is careful about fault-tolerant userspace reads, but it is still tightly coupled to kernel socket structure layouts (`sockaddr_in`, `sockaddr_in6`, `in6_u.u6_addr8`). This header is the best place to study how LTTng enriches syscall trace payloads beyond the generator’s default behavior.
