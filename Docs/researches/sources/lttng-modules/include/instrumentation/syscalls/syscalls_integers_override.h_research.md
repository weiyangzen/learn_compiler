# Research: sources/lttng-modules/include/instrumentation/syscalls/syscalls_integers_override.h

Source group: `group-007301-c52c4a4e7495`
Grouped report: `Docs/researches/groups/group-007301-c52c4a4e7495_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/syscalls_integers_override.h`
- Purpose: shared hand-written overrides for integer-argument syscalls, mainly to improve semantic decoding of bitfields and ABI quirks.
- Important symbols/config: `CONFIG_LTTNG_EXPERIMENTAL_BITWISE_ENUM` enables richer enum/bitfield metadata for `mmap` and `fcntl`. `OVERRIDE_32_mmap`/`OVERRIDE_64_mmap` replace default mmap tracing; `OVERRIDE_32_fcntl`/`OVERRIDE_64_fcntl` replace `fcntl` only in experimental mode. Kernel-version guards selectively expose newer flag constants.
- Dependencies: depends heavily on LTTng custom-field/type macros, kernel constants like `MAP_*`, `PROT_*`, `F_*`, and byte-order macros to build CTF layouts.
- Integration role: shared across architectures via generated per-arch headers, so one override definition can refine multiple ABIs at once.
- Risks/study notes: this file trades simplicity for richer trace semantics. The custom split of `mmap(flags)` into mapping type plus options depends on fixed reserved-bit assumptions; if kernel ABI semantics change, readers and writers must stay synchronized. Study the `ctf_custom_field` path carefully: writer emits one integer, reader interprets it as a struct.
