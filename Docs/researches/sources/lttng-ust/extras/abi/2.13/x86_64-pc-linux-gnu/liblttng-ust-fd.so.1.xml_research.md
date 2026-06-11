# Research: sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-fd.so.1.xml

Source group: `group-007362-1171d1b8e562`
Grouped report: `Docs/researches/groups/group-007362-1171d1b8e562_research.md`

## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-fd.so.1.xml`
- Purpose: ABI corpus for `liblttng-ust-fd.so.1`, which interposes file-descriptor and `FILE*` close operations.
- Important symbols: exports `close(int)` and `fclose(FILE*)` as defined functions from `lttng-ust-fd.c`. A second ABI block exposes common logging globals `lttng_ust_log_level` and `lttng_ust_log_critical_action`.
- Key configuration/types: the XML captures glibc `FILE` / `_IO_FILE` layout in detail because `fclose` is part of the ABI surface. That makes libc struct compatibility directly relevant to this snapshot.
- Dependencies: depends on `liblttng-ust.so.1`, `liblttng-ust-tracepoint.so.1`, `liblttng-ust-common.so.1`, `librt`, `libdl`, `libnuma`, `libpthread`, and `libc`.
- Integration role: likely observes or traces descriptor and stream teardown by wrapping the standard close APIs; the ABI view confirms that the library participates at libc boundary points rather than only via internal helper calls.
- Risks: exporting `close` and `fclose` makes this library very sensitive to interposition ordering and libc ABI details. The embedded `_IO_FILE` layout is platform/libc-specific, so ABI comparison across libc versions may be noisy or fragile.
- Study notes: unlike the `dl` library, this XML does not surface any LTTng tracepoint provider globals in the visible excerpt; the public ABI is dominated by the two close wrappers and shared logging state.
