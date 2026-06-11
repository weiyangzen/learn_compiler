# Research: sources/lttng-tools/src/bin/lttng-crash/lttng-crash.cpp

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/src/bin/lttng-crash/lttng-crash.cpp`
Purpose: CLI tool that extracts ring-buffer crash dumps into readable traces and optionally launches a viewer. Important symbols: crash ABI structs (`crash_abi_unknown/0_0/1_0`), normalized `lttng_crash_layout`, `parse_args()`, `get_crash_layout*()`, `copy_crash_subbuf()`, `extract_*()` and recursive delete/view helpers. Depends on common I/O helpers, endian swaps, viewer spawning, filesystem traversal, and embedded ABI knowledge of LTTng UST ring buffers. Integration role: converts raw per-buffer dump files plus metadata into an output trace directory, then optionally displays it. Risks/study notes: this is binary-format-sensitive code with packed structs, direct pointer casts, byte-order handling, and manual path building; kernel crash layout is explicitly unsupported, and several string/path manipulations are delicate.
