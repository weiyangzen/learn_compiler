# Research: sources/sysprof/src/libsysprof/sysprof-recording.c

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-recording.c`
Purpose: core recording lifecycle implementation. Important symbols/config: `_sysprof_recording_new()`, `_start()`, `sysprof_recording_fiber()`, stop/wait async wrappers, file attachment helpers (including privileged `/proc` reads and optional gzip), diagnostics/error submission, metadata emission, subprocess spawning/monitoring, and capture time-range finalization. Dependencies: libdex scheduler/channel/futures, system info APIs, GIO file/stream APIs, capture writer/reader. Integration: drives privilege acquisition, instrument prepare/record/augment sequencing, spawned target process monitoring, and final capture augmentation. Risks/study notes: metadata capture includes environment and host details, which is privacy-sensitive; `do_compress()` allocates output buffer equal to input size, so gzip can fail for incompressible data and silently falls back; fatal diagnostics trigger `stop_async()` rather than immediate hard abort.
