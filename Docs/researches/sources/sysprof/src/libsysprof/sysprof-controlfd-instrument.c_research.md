# Research: sources/sysprof/src/libsysprof/sysprof-controlfd-instrument.c

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-controlfd-instrument.c`
- Purpose: Unix-only instrument that negotiates a control socket with a spawned process, receives `"CreatRing\0"` requests, hands back mapped-ring FDs, drains raw capture frames, and cats them into the recording.
- Important symbols/config: `prepare()` injects `SYSPROF_CONTROL_FD` into the spawnable; `record_fiber()` builds a temp capture writer on a memfd, registers `GSource`s per ring, and later concatenates into the real writer.
- Dependencies/integration: ties together `SysprofSpawnable`, `GUnixConnection`, `MappedRingBuffer`, `mapped_ring_buffer_create_source_full()`, raw frame writer `_sysprof_capture_writer_add_raw()`, and Dex async I/O.
- Risks/study notes: `if (!(mem_fd = sysprof_memfd_create (...)))` is a bad failure check because `-1` is truthy and `0` is falsely treated as failure; protocol literal `"CreatRing\0"` and raw frame acceptance are binary/protocol sensitive.
