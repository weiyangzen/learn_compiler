# Research: sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile.so.1.xml

Source group: `group-007362-1171d1b8e562`
Grouped report: `Docs/researches/groups/group-007362-1171d1b8e562_research.md`

## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-cyg-profile.so.1.xml`
- Purpose: ABI corpus for `liblttng-ust-cyg-profile.so.1`, the standard cyg-profile instrumentation library.
- Important symbols: same exported hook surface as the fast variant, `__cyg_profile_func_enter(void*, void*)` and `__cyg_profile_func_exit(void*, void*)`, but backed by `lttng-ust-cyg-profile.c`. Provider metadata symbols are the non-fast names: `lttng_ust_tracepoint_lttng_ust_cyg_profile___func_entry`, `...___func_exit`, `lttng_ust__probe_desc___lttng_ust_cyg_profile`, and `lttng_ust_tracepoint_provider_lttng_ust_cyg_profile`.
- Key configuration/types: records the same x86_64 layouts for core LTTng UST tracepoint/event descriptor structs and helper structs from `tracepoint.h` / `ust-events.h`. The enum and pointer graph show that the hook ABI is tightly coupled to the tracepoint provider schema.
- Dependencies: same linked runtime set as the fast library: LTTng UST core/tracepoint/common plus libc-side support libraries.
- Integration role: provides the canonical `__cyg_profile_*` entry points for compiler instrumentation and bridges them into the `lttng_ust_cyg_profile` tracepoint provider declared in `lttng-ust-cyg-profile.h`.
- Risks: any rename of provider globals or alteration of event descriptor layouts changes the ABI snapshot. Since the prompt only shows the XML, the semantic difference from the fast implementation is not inspectable beyond symbol/header naming.
- Study notes: this file is useful as a baseline for ABI comparison against the fast variant; externally visible function signatures are identical, so consumers mainly distinguish them by soname and provider namespace.
