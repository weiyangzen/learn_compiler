# Research: sources/sysprof/src/libsysprof/sysprof-document-frame-private.h

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-frame-private.h`
Core private ABI for all mapped document frames: it stores the mapped file, raw frame pointer, time offset, frame length, endian-swap flag, subtype hooks, and safe bounded C-string helpers. The biggest study point is the swap macro family using `*_TO_LE/BE`; with a `needs_swap` flag that naming/behavior deserves careful verification because it does not obviously mean “convert from foreign-endian capture data to host values.”
