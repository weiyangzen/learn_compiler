# Research: sources/perfetto/src/traced_relay/socket_relay_handler.h

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/traced_relay/socket_relay_handler.h`
- Purpose: declares the polling utility, buffered socket wrapper, and relay handler.
- Important symbols: `FdPoller::Watcher`; `SocketWithBuffer` with fixed `kBuffSize = ipc::kIPCBufferSize`; `SocketPair`; `SocketRelayHandler` with I/O thread, `pending_tasks_`, `socket_pairs_by_fd_`.
- Dependencies: `poll.h`, `EventFd`, `FlatHashMap`, `UnixSocketRaw`, IPC basic types.
- Integration role: infrastructure layer beneath `RelayService`, not specific to Perfetto protocol framing.
- Risks: `SocketWithBuffer::DequeueData()` uses `memmove`, so heavy traffic may incur copying; `RunOnIOThread` queues `packaged_task<void()>`, so shutdown/ordering correctness matters.
