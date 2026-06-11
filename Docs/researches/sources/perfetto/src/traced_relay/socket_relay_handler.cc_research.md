# Research: sources/perfetto/src/traced_relay/socket_relay_handler.cc

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/traced_relay/socket_relay_handler.cc`
- Purpose: implements low-level bidirectional socket forwarding on a dedicated I/O thread using `poll(2)` and per-socket buffers.
- Important symbols: `FdPoller::{Poll,Notify,WatchFd,UnwatchFd,RemoveWatch}`; `SocketRelayHandler::{AddSocketPair,Run,OnFdReadable,OnFdWritable,GetSocketPair,RemoveSocketPair}`.
- Dependencies: `poll`, `EventFd`, `UnixSocketRaw`, `Watchdog`, thread/mutex utilities.
- Integration role: data-plane engine for relaying arbitrary producer IPC bytes once `RelayService` has paired local and remote sockets.
- Risks: POLLHUP/POLLERR are only logged/ignored at poller level and actual closure is inferred from read/write failures; TODO notes remaining buffered data is dropped on disconnect; backpressure handling disables `POLLIN` when buffers fill, so correctness depends on re-enabling writes/reads carefully.
- Study notes: work is marshaled onto the I/O thread via `RunOnIOThread()` and `EventFd` wakeups; `SocketRelayHandler` owns socket lifetime through `SocketPair`.
