# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-ust-statedump.h

Source group: `group-007375-3a45787d8486`
Grouped report: `Docs/researches/groups/group-007375-3a45787d8486_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-ust-statedump.h`
- Purpose: private interface for the statedump subsystem.
- Important symbols: `lttng_ust_statedump_init`, `lttng_ust_statedump_destroy`, and `do_lttng_ust_statedump`, all hidden-visibility.
- Dependencies: only includes `lttng/ust-events.h` for required visible types.
- Integration role: consumed by the communication/bootstrap layer and by the statedump implementation itself.
- Risks: minimal by itself; it exists to keep statedump entry points out of the public ABI surface.
- Study notes: this header is a thin seam between runtime orchestration and the statedump implementation.
