# Research: sources/systemtap/runtime/sym.c

Source group: `group-007659-c4991542184f`
Grouped report: `Docs/researches/groups/group-007659-c4991542184f_research.md`

## `sources/systemtap/runtime/sym.c`
- Purpose: symbol/module/source-line lookup runtime for kernel and user addresses, plus build-id verification and fallback wrappers for missing kallsyms exports.
- Important symbols/config:
  - Relocation helpers: `_stp_kmodule_relocate`, `_stp_umodule_relocate`.
  - Module lookup: `_stp_kmod_sec_lookup`, `_stp_umod_lookup`, `_stp_kallsyms_lookup`.
  - DWARF line lookup: `_stp_linenumber_lookup`; older-DWARF filename parsing via `_stp_filename_lookup`.
  - Build-id validation: `_stp_build_id_check`, `_stp_module_check`, `_stp_kmodule_check`, `_stp_usermodule_check`.
  - Formatting front-end: `_stp_snprint_addr`, `_stp_print_addr`.
  - Compatibility shims: replacement `kallsyms_lookup_name`, `kallsyms_on_each_symbol`, `module_kallsyms_on_each_symbol` when not exported.
- Dependencies:
  - Includes [`sym.h`](sources/systemtap/runtime/sym.h), `vma.c`, `stp_string.c`, optional `unwind/unwind.h`.
  - Uses `_stp_modules[]` metadata emitted elsewhere, VMA lookup helpers, user/kernel memory access helpers, DWARF pointer decoding, and optional `struct context` support through [`sym2.c`](sources/systemtap/runtime/sym2.c).
- Integration role:
  - Converts raw addresses into symbol/module/line/file strings for tracing output.
  - Validates runtime-loaded binaries/modules against embedded build IDs.
  - Bridges missing kernel symbol-lookup exports through relocation/kallsyms indirection.
- Risks:
  - DWARF line parser is hand-rolled and version-sensitive; many bounds checks exist, but it remains easy to get wrong across producer variants.
  - User memory reads and build-id checks depend on compatibility paths like `set_fs`, `get_user`, or `__access_process_vm_noflush`, which vary heavily by kernel generation.
  - `_stp_snprint_addr` mixes multiple flags into many formatting branches; behavior is correct-by-convention rather than simple composition.
- Study notes: start from `_stp_snprint_addr()` for consumers, then trace back into `_stp_kallsyms_lookup()` and `_stp_linenumber_lookup()`.
