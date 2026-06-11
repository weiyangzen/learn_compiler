# Research: sources/sysprof/src/libsysprof-capture/tests/rewrite-pid.c

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/tests/rewrite-pid.c`
- Purpose: mutating utility that rewrites `frame->pid` values in a capture file from one PID to another.
- Important symbols/configuration: `rewrite_pid()` walks the raw file buffer from after `SysprofCaptureFileHeader`, applies endian-aware swapping, and updates matching frame PIDs; `parse_args()` validates `FILE OLD_PID NEW_PID`.
- Dependencies/integration: uses GIO `GFile`/`GBytes`, raw capture structs, and writes the modified bytes back in place.
- Risks/study notes: byte-swapping of `old_pid`/`new_pid` uses `GUINT16_SWAP_LE_BE` even though `pid` is a 32-bit field, which looks incorrect. The frame-walk loop trusts `frame->len` and does not validate progress against malformed data, so corrupt captures could cause overrun or infinite-loop behavior.
