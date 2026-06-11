# Research: sources/sysprof/src/libsysprof/sysprof-proxied-instrument.h

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-proxied-instrument.h`
Purpose: public constructors and type declarations for the proxied instrument. Important symbols: `sysprof_proxied_instrument_new()` and the `new_with_options()` variant added in 49. Dependencies: GIO bus types, `sysprof-instrument.h`. Integration: lets clients attach remote profiler producers into a local profile session. Study note: options must be a `G_VARIANT_TYPE_VARDICT`.
