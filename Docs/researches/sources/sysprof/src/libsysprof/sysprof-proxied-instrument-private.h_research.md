# Research: sources/sysprof/src/libsysprof/sysprof-proxied-instrument-private.h

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-proxied-instrument-private.h`
Purpose: internal field layout for a D-Bus-backed proxy instrument. Important symbols/config: bus type, bus name, object path, options vardict, and `call_stop_first` flag. Dependencies: `sysprof-instrument-private.h`, public proxied-instrument header. Integration: supports delegating profiling to another process/service exposing `org.gnome.Sysprof3.Profiler`. Study note: no visible public API exposes `call_stop_first`, so it appears to be internal-only policy.
