# Research: sources/mold/third-party/tbb/src/tbb/tools_api/ittnotify_static.h

Source group: `group-007409-6937cf29b848`
Grouped report: `Docs/researches/groups/group-007409-6937cf29b848_research.md`

## `sources/mold/third-party/tbb/src/tbb/tools_api/ittnotify_static.h`
Macro inventory of ITT APIs. The same file is included multiple times with different `ITT_STUB`/`ITT_STUBV` definitions to generate fallback wrappers, function-pointer declarations, and API metadata tables.

- Important symbols/configuration: `__ITT_INTERNAL_INIT` gates the small subset with static local implementations (for example `domain_create`, `string_handle_create`, `counter_create`, pause/resume, thread naming, histogram helpers); the non-internal branch lists the broader API surface, grouped by `__itt_group_*`.
- Dependencies: requires `ittnotify_config.h` plus caller-provided `ITT_STUB`/`ITT_STUBV` macros. The file is data-driven input to `ittnotify_static.c`, not a standalone header with normal declarations.
- Integration role: centralizes the ABI inventory so the library can build function pointer storage, init stubs, null fallbacks, and DLL symbol lookup tables from one source of truth.
- Risks: correctness depends on inclusion context. A missing or mismatched macro definition changes generated code silently; symbol names in `func_name_in_dll` must stay aligned with actual collector exports.
- Study notes: treat it as an X-macro table. Read it alongside the two inclusion sites in `ittnotify_static.c` to see how the same rows become wrappers vs metadata.
