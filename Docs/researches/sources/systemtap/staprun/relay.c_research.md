# Research: sources/systemtap/staprun/relay.c

Source group: `group-007664-ddebdb9d6299`
Grouped report: `Docs/researches/groups/group-007664-ddebdb9d6299_research.md`

## `sources/systemtap/staprun/relay.c`
Purpose: relayfs/procfs trace transport for `stapio`, including per-CPU readers, bulk vs serialized output, rotating output files, monitor output buffering, and lost-message accounting.

Important symbols/configuration:
- Global I/O state: `out_fd[]`, `relay_fd[]`, `reader[]`, `avail_cpus[]`, `monitor_end`.
- Output modes:
  - bulk mode: per-CPU reader writes directly, optionally one file per CPU
  - serialized mode: per-CPU readers enqueue `serialized_message` records into a heap; serializer thread emits in sequence order
- Rotation support:
  - `fsize_max`, `fnum_max`
  - backlog timestamps via `time_backlog[]`
  - `SIGUSR2` triggers manual file switch
- Heap machinery uses `gheap.h` with inverted comparison to behave as a min-queue on sequence numbers.

Dependencies:
- `staprun.h`, `gheap.h`, monitor hooks, control protocol (`send_request(STP_BULK, ...)`).
- Kernel trace files under debugfs/procfs, one `traceN` per CPU.
- pthreads, polling, affinity APIs.

Integration role:
- Core data plane for moving trace output from kernel buffers to stdout/files/monitor UI.
- `init_relayfs()` discovers trace files, opens outputs, installs `SIGUSR2` handler, and starts worker threads.

Risks:
- Complex multithreaded shutdown and ordering behavior.
- Serialized mode intentionally tolerates gaps after a timeout; this preserves liveness but can reorder assumptions around loss.
- Bulk writer path writes header and payload with `rc |= write(...)`; partial-write accounting there is weak.
- Several counters are atomic only when `stdatomic.h` is available.
- `reader_timeout_ms` directly influences shutdown latency and drain behavior.

Study notes:
- The serialized path is the more modern/interesting one: it repairs inter-CPU ordering using transport sequence numbers.
- Debug comments document known loss/resync behavior rather than pretending the transport is perfectly reliable.
