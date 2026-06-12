# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/fifo.cc

## Purpose
`fifo.cc` implements Cygwin FIFOs using Windows named pipes. A FIFO reader owns one or more server-side named pipe instances, writers connect as pipe clients, and shared memory coordinates open reader/writer counts, ownership transfer, select readiness, and connection state across processes.

## Important APIs/Data Structures
- `fhandler_fifo` implements FIFO-specific `open`, `raw_read`, `close`, `fcntl`, `dup`, `fixup_after_fork`, `fixup_after_exec`, `set_close_on_exec`, `fstat`, `fstatvfs`, and `lseek`.
- `fifo_client_handler` tracks a server pipe instance handle, connection state, and `last_read` status for one connected or listening writer.
- Connection states include `fc_unknown`, `fc_error`, `fc_disconnected`, `fc_closing`, `fc_listening`, `fc_connected`, and `fc_input_avail`.
- Named objects include the FIFO pipe name, `read_ready`, `write_ready`, `writer_opening`, `owner_needed_evt`, `owner_found_evt`, `update_needed_evt`, `cancel_evt`, `thr_sync_evt`, and `select_sem`.
- Shared memory stores reader/writer counters, owner and pending-owner IDs, handler-list transfer state, and locks used by readers and their helper threads.
- `shared_fc_handler` is a shared section used to transfer pipe-instance handler information between reader owners.

## Control Flow
`open` first classifies the descriptor as reader, writer, or duplexer from `O_ACCMODE`. All open paths create per-FIFO named readiness events. Reader opens create or attach shared memory, create shared handler storage, create owner events, initialize reader identity, increment the shared reader count, possibly become owner, start `fifo_reader_thread`, signal `read_ready`, and either wait for a writer or open an internal writer side for `O_RDWR`. Writer opens signal `writer_opening`, wait for `read_ready`, connect to a named pipe instance with `open_pipe` or `wait_open_pipe`, attach shared memory, set the pipe's nonblocking state, increment writer count, signal `write_ready`, and clear `writer_opening`.

The reader side creates pipe instances with `NtCreateNamedPipeFile` through `create_pipe_instance`. The helper thread listens for writers, updates `fifo_client_handler` state, creates additional server instances, and participates in ownership transfer. When multiple readers exist, only the owner maintains the active handler list. A non-owner reader that needs to read calls `take_ownership`, requests an update, waits for `owner_found_evt`, and then reads from the duplicated handler list.

`raw_read` creates a temporary event and loops until data, EOF, nonblocking failure, interruption, or cancellation. Under the reading lock it ensures ownership, then polls handlers in three passes: the previous successful writer, handlers already marked `fc_input_avail`, and then every connected handler. `nt_read` performs nonblocking NT pipe reads with an event wait for pending completion. Pipe broken and empty statuses update handler states; no connected writers plus FIFO EOF returns a zero-length read.

`close` releases select waiters, decrements writer or reader counts, resets readiness events when counts drop to zero, coordinates owner handoff so another reader can duplicate handler state before old handles are closed, stops the reader thread, closes all pipe instances, unmaps shared sections, and closes all named events and semaphores. `dup`, fork fixup, and exec fixup duplicate or reopen shared objects and start a fresh reader thread when the duplicated descriptor is a reader.

## Dependencies
- NT named pipe APIs: `NtCreateNamedPipeFile`, `NtOpenFile`, `NtFsControlFile`, `NtReadFile`, `NtQueryInformationFile`, `NtSetInformationFile`, `NtClose`, and NPFS root access through `npfs_handle`.
- Windows events, semaphores, shared sections, duplicate-handle operations, process IDs, and object inheritance flags.
- Cygwin `cygthread`, `cygwait`, signal/cancellation machinery, security attributes, shared info, dtable/path/device state, and pipe/fifo base classes.
- `fhandler_disk_file` is instantiated for FIFO backing-file metadata and `statvfs` delegation.

## Integration Points
- Select/poll code relies on `select_sem`, handler states, and `fifo_client_handler::query_and_set_state`.
- POSIX open semantics for blocking readers/writers are modeled with `read_ready`, `write_ready`, and `writer_opening`.
- `fcntl(F_SETFL)` synchronizes Cygwin `O_NONBLOCK` with the Windows pipe completion mode when a writer handle exists.
- `fstat` and `fstatvfs` bridge to the backing filesystem path rather than treating pipe handles as normal files.
- Fork, exec, close-on-exec, and dup handling preserve shared FIFO accounting and named object inheritance across process boundaries.

## Risks
- Ownership transfer is concurrency-heavy; incorrect lock ordering or missed event signaling can deadlock readers or lose pipe instances.
- Stale shared memory is possible if a handle remains open after all FIFO descriptors close, so open-time initialization must handle reused sections carefully.
- Named pipe status values differ by read and write context; treating `STATUS_PIPE_EMPTY` as closure on the reader side would break nonblocking reads.
- Multiple simultaneous writers can exhaust available instances temporarily, requiring retry paths to avoid spurious open failure.
- Reader thread cancellation and close ordering must avoid closing pipe handles while another reader is duplicating them.

## Test/Build Signals
- FIFO tests should cover blocking and nonblocking open for reader, writer, and `O_RDWR`, including no-reader `ENXIO` cases.
- Read tests should cover multiple writers, partial reads, writer disconnect, EOF, select readiness, signal interruption, cancellation, and ownership transfer between multiple readers.
- Lifecycle tests should cover dup, fork, exec, close-on-exec, descriptor close races, and shared-memory cleanup.
- `fcntl(F_SETFL)` tests should verify runtime toggling of nonblocking mode on writer and duplex descriptors.
- Build coverage needs NT pipe, shared-memory, event, cygthread, and Cygwin signal/cancellation paths enabled.
