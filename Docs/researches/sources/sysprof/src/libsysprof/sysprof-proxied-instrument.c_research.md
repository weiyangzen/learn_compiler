# Research: sources/sysprof/src/libsysprof/sysprof-proxied-instrument.c

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-proxied-instrument.c`
Purpose: instrument that starts/stops a remote profiler over D-Bus, gives it a memfd to write capture data, and concatenates that capture back into the local recording. Important symbols/config: `Record` payload, `sysprof_proxied_instrument_record_fiber()`, `create_empty_dictionary()`, construct-only bus/object properties, and option passing via `(@a{sv}h)`. Dependencies: libdex D-Bus helpers, memfd utility, capture reader/writer, GUnixFDList. Integration: enables hybrid recording where another process/service produces part of the capture. Risks/study notes: remote data is merged only after stop, not streamed live; stop failures after cancellation only warn; `call_stop_first` exists to cancel stale remote recordings before starting a new one.
