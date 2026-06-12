# Research: sources/make/src/remote-cstms.c

## Purpose

`remote-cstms.c` implements GNU Make's optional remote job export interface for the unsupported Customs daemon. It decides when a job can be exported, prepares a Customs waybill, asks a remote host to import the job, then runs a local `export` helper process that mediates the remote execution.

## Important APIs/Data Structures

- `remote_description` is set to `"Customs"` to describe the active remote backend.
- `EXPORT_COMMAND` names the local export client executable.
- `permit` stores the `ExportPermit` acquired by `start_remote_job_p()` and consumed by `start_remote_job()`.
- `normalized_cwd` stores a Customs-normalized starting directory.
- Backend API functions include `remote_setup()`, `remote_cleanup()`, `start_remote_job_p()`, `start_remote_job()`, `remote_status()`, `block_remote_children()`, `unblock_remote_children()`, and `remote_kill()`.

## Control Flow

`start_remote_job_p()` lazily initializes Customs integration. It honors `GNU_MAKE_NO_CUSTOMS`, enables RPC debug logging when requested, pings the daemon, normalizes the starting directory, then uses the current job-slot/load state to keep the first or local-load-covered jobs local. If export is allowed, it asks `Customs_Host()` for a host permit and returns true only when the permit is usable.

`start_remote_job()` creates UDP/TCP sockets, builds a Customs waybill with command, environment, return port, and normalized directory, adjusts uid/gid fields, and sends an RPC import request with a timeout. On success it forks with `vfork()`, and the child execs `/usr/local/bin/export` with socket descriptors and permit id. The parent closes sockets and reports the helper process id as a local child.

The status, signal blocking, and kill functions are effectively unimplemented for true remote children; status returns `-1`, blocking functions no-op, and kill returns `-1`.

## Dependencies

This file depends on `makeint.h`, `<sys/time.h>` when available, `<netdb.h>`, `customs.h`, `commands.h`, `debug.h`, `filedef.h`, and `job.h`. It calls Customs/RPC APIs such as `Customs_Ping`, `Customs_NormPath`, `Customs_Host`, `Customs_MakeWayBill`, `Rpc_UdpCreate`, `Rpc_TcpCreate`, `Rpc_Call`, `Rpc_ErrorMessage`, and `Customs_Port`, plus make internals for command exec and signal unblocking.

## Integration Points

- The job layer calls the remote backend through the standard remote interface declared elsewhere.
- `job_slots_used` and `max_load_average` influence whether work stays local.
- `starting_directory` from startup is normalized and embedded in each waybill.
- The child uses `exec_command()` to run the external export helper with the normal job environment.

## Risks

- The file is explicitly unsupported and relies on legacy Customs headers, daemon behavior, and `/usr/local/bin/export`.
- `start_remote_job()` reports `*is_remote = 0`, so the helper process is tracked locally even though the actual command is remote.
- Failure paths around sockets and `vfork()` must avoid unsafe child-side work; the child uses static argument buffers.
- True remote status/kill support is not implemented, so lifecycle control is delegated to the helper process.
- Export decisions depend on global job counts and load average semantics; misconfiguration can unexpectedly disable export.

## Test/Build Signals

- Build success requires Customs development headers/libraries and network/RPC definitions.
- Functional tests need a running Customs daemon, a valid normalized starting directory, and the export helper in `EXPORT_COMMAND`.
- Signals include debug messages for export refusal, successful `"exported to"` diagnostics, and fallback to local execution when `GNU_MAKE_NO_CUSTOMS` is set or ping/normalization fails.
