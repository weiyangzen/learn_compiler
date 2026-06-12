# Research: sources/valgrind/coregrind/m_gdbserver/remote-utils.c

## Purpose

`remote-utils.c` implements the embedded gdbserver's transport and packet utilities. It creates and manages vgdb FIFOs/shared memory, detects remote activity, reads/writes GDB remote-protocol packets, encodes/decodes hex and binary payloads, and formats common stop/memory/register replies.

## Important APIs/Data Structures

- Transport globals include `remote_desc`, `write_remote_desc`, `shared`, `from_gdb`, `to_gdb`, `shared_mem`, `mknod_done`, and `remote_desc_pollfdread_activity`.
- `remote_open`, `remote_finish`, `remote_close`, `remote_connected`, and `remote_desc_activity` manage FIFO/shared-memory lifecycle and connection state.
- `putpkt_binary`, `putpkt`, `getpkt`, and `readchar` implement GDB remote framing, checksums, acknowledgements, and no-ack mode.
- Encoding helpers include `unhexify`, `decode_address`, `heximage`, `remote_escape_output`, `decode_m_packet`, `decode_M_packet`, and `decode_X_packet`.
- `prepare_resume_reply` formats `T`, `W`, and `X` stop/exit replies with expedited registers, watchpoint/syscall data, and thread ID.
- `VG_(set_ptracer)` adjusts Linux ptrace permissions when Yama restrictions are active.

## Control Flow

`remote_open` builds per-process FIFO and shared-memory names from the vgdb prefix, PID, user, and host, creates or reuses the resources, writes a `VgdbShared` control block, maps it, creates FIFOs, and opens the read side. Activity checks use shared-memory counters first to avoid polling when vgdb has not written anything.

When a packet is read, `getpkt` waits for `$`, accumulates bytes until `#`, validates the checksum, sends `+` or `-` unless no-ack mode is enabled, and returns the payload length. `putpkt_binary` frames a response, applies run-length encoding where useful, writes to the output FIFO, and waits for acknowledgement unless no-ack mode is active. Connection errors reset descriptors and reopen the transport after a short synchronization delay.

Memory packet decoders parse `m`, `M`, and `X` packet payloads into address, length, and decoded data. Stop-reply formatting pulls target state from gdbserver target hooks and register-cache helpers.

## Dependencies

- Valgrind core syscall, signal, option, address-space, and scheduler wrappers.
- `server.h` for packet sizes, `VgdbShared`, target hooks, logging, register helpers, and protocol globals.
- GDB remote protocol framing, checksum, escaping, and signal conventions.
- Linux-specific `prctl(PR_SET_PTRACER, ...)` when available.

## Integration Points

`server.c` uses this file for all packet I/O and packet decoding. `m_gdbserver.c` calls `remote_open`, `remote_finish`, `remote_close`, and `remote_desc_activity` to coordinate scheduler polling, ptrace-forced invocation, fork cleanup, detach, and exit. `vgdb` must agree with the FIFO/shared-memory naming and `VgdbShared` layout.

## Risks

Transport state is global and must be reset carefully after fork, detach, EOF, and poll errors. FIFO open ordering prevents deadlocks but leaves race windows that are handled by retries and resets. Packet buffers assume `PBUFSIZ + POVERHSIZ` sizing and rely on callers to clamp requested lengths. `hexify` and binary escaping require correct buffer calculations. Lost vgdb processes, stale FIFOs, and ptrace permission failures can leave gdbserver unreachable.

## Test/Build Signals

Runtime signals include successful `target remote | vgdb` connection, no-ack negotiation, reliable packet checksum handling, reconnect after detach/EOF, correct binary `X` packet writes, and stop replies containing thread/watch/syscall fields. Build signals should cover Linux ptrace-scope code and non-Linux paths where `PR_SET_PTRACER` is absent.
