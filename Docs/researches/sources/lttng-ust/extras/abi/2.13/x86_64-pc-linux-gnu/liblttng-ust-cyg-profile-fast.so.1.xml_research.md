# Research: sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile-fast.so.1.xml

Source group: `group-007362-1171d1b8e562`
Grouped report: `Docs/researches/groups/group-007362-1171d1b8e562_research.md`

## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile-fast.so.1.xml`
- Purpose: libabigail-style ABI snapshot for `liblttng-ust-cyg-profile-fast.so.1`, documenting the exported ELF surface and the referenced C/header types used by the fast function-entry/exit profiling shim.
- Important symbols: only two exported functions are defined, `__cyg_profile_func_enter(void*, void*)` and `__cyg_profile_func_exit(void*, void*)`, from `lttng-ust-cyg-profile-fast.c`. The ABI also exposes provider metadata symbols such as `lttng_ust_tracepoint_lttng_ust_cyg_profile_fast___func_entry`, `...___func_exit`, `lttng_ust__probe_desc___lttng_ust_cyg_profile_fast`, and `lttng_ust_tracepoint_provider_lttng_ust_cyg_profile_fast`.
- Key configuration/types: the XML fixes 64-bit ELF/x86_64 layout and records exact layouts for `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, `lttng_ust_probe_desc`, `lttng_ust_event_desc`, `lttng_ust_tracepoint_class`, and tracepoint loader/destructor helper structs from `tracepoint.h`. `lttng_ust_type` enum values are also ABI-relevant.
- Dependencies: linked against `liblttng-ust.so.1`, `liblttng-ust-tracepoint.so.1`, `liblttng-ust-common.so.1`, plus `librt`, `libdl`, `libnuma`, `libpthread`, `libc`, and the ELF loader.
- Integration role: this library is an interposition target for compiler-generated `-finstrument-functions` hooks, and routes those callbacks into LTTng UST tracepoints via the provider/header metadata referenced here.
- Risks: ABI compatibility depends on symbol names and exact struct layouts staying stable; changes to tracepoint metadata fields or provider symbol names would break ABI diffs and potentially external tooling. Because only the ABI view is present, runtime fast-path behavior cannot be verified here.
- Study notes: compared with the non-fast variant, the visible difference is mainly provider/header identity (`lttng_ust_cyg_profile_fast` and `lttng-ust-cyg-profile-fast.*`), not the exported hook signatures.
