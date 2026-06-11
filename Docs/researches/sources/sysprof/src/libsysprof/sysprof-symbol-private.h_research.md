# Research: sources/sysprof/src/libsysprof/sysprof-symbol-private.h

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof-symbol-private.h`
- Private layout for `SysprofSymbol`, exposing cached hashes, ref-counted strings, address range, kind, and bitfields like `is_fallback` and `is_kernel_process`.
- Important helpers: `_sysprof_symbol_new()`, `_sysprof_symbol_copy()`, `_sysprof_symbol_equal()`, `_sysprof_symbol_is_context_switch()`, and `_sysprof_symbol_is_system_library()`.
- Risks/study notes: `_sysprof_symbol_equal()` has an intentional special case where differing hashes can still compare equal if either `binary_path` is `NULL`, which loosens identity for bundled/partial symbol sources.
