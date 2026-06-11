# Research: sources/systemtap/dwflpp.cxx

Source group: `group-007648-abeaa8885c1d`
Grouped report: `Docs/researches/groups/group-007648-abeaa8885c1d_research.md`

## `sources/systemtap/dwflpp.cxx`

- Purpose: implements `dwflpp`, a stateful C++ wrapper around elfutils `libdwfl`/`libdw` for SystemTap. It resolves modules, compilation units, functions, source lines, variables, types, call sites, PLT entries, notes, and probe-safety rules from DWARF and ELF metadata.
- Important symbols:
  - `dwflpp::{setup_kernel,setup_user,get_module_dwarf,focus_on_*}` establish the active module/CU/function context and load DWARF.
  - Cache builders and iterators such as `iterate_over_cus`, `iterate_over_functions`, `iterate_over_inline_instances`, `iterate_over_call_sites`, `get_die_parents`, `get_cu_lines_sorted_by_lineno`, and `check_cu_entry_pc` reduce repeated libdw traversals.
  - Type/variable resolution flows through `declaration_resolve`, `find_variable_and_frame_base`, `translate_location`, `translate_components`, `translate_final_fetch_or_store`, and `translate_pointer`.
  - Probe-target selection helpers include `iterate_over_srcfile_lines`, `iterate_over_labels`, `iterate_over_callees`, `resolve_prologue_endings`, `function_entrypc`, and `die_entrypc`.
  - Safety filters are centralized in `blocklisted_p`, `build_kernel_blocklist`, `build_user_blocklist`, `get_blocklist_section`, and `in_kprobes_function`.
- Dependencies/configuration:
  - Heavy dependence on elfutils APIs: `dwfl_module_getdwarf`, `dwarf_getscopes`, `dwarf_getlocation_addr`, `dwfl_module_return_value_location`, `dwfl_module_dwarf_cfi`, `dwfl_module_eh_cfi`, `dwfl_module_getsymtab`, ELF section/program-header iteration, and regex/glob/fnmatch helpers.
  - Coupled to SystemTap infrastructure via `systemtap_session`, semantic-error reporting, tokenized symbol expressions, `location_context`, RPM/debuginfo lookup, spawned `ldd`-style library discovery, and session verbosity/guru-mode flags.
  - Contains architecture/compiler-specific handling: supported `.plt` decoding for `EM_386`, `EM_X86_64`, `EM_ARM`, `EM_AARCH64`; GCC-version and `-mfentry` heuristics in `resolve_prologue_endings`, `has_valid_locs`, and `pr15123_retry_addr`.
- Integration role: this is the DWARF/ELF semantic engine used after higher-level probe parsing. It bridges probe expressions like locals, returns, members, arrays, enums, source-line probes, and callee relationships into concrete addresses or location programs SystemTap can emit/use.
- Risks:
  - Highly stateful API: many methods assume `module`, `cu`, and `function` have already been focused correctly; misuse can silently affect later lookups.
  - Manual ownership and raw-pointer caches are pervasive; destructor cleanup is explicit and correctness depends on consistent allocation patterns.
  - Several heuristics are compiler-, version-, and architecture-sensitive; wrong assumptions can misresolve line records, prologue ends, or variable locations.
  - `iterate_over_libraries` shells out to the runtime loader and parses text output, which is brittle and interpreter allowlist based.
  - Some features intentionally support only partial architectures or ELF layouts, for example `.plt` probing and blocklist section logic.
- Study notes:
  - Read this file as four subsystems: module/CU/function discovery, caching/indexing, location-expression translation, and probe-safety filtering.
  - The most central execution path for variable access is `find_variable_and_frame_base` -> `translate_location` -> `translate_components` -> `translate_final_fetch_or_store`.
  - Inline/call-site support is substantial: abstract-origin handling, physical-vs-logical scope walking, and external callee recovery are key to nontrivial probes.
  - Error reporting is rich and often includes DIE offsets, source locations, and alternative line/location suggestions; that is part of the intended UX contract.
