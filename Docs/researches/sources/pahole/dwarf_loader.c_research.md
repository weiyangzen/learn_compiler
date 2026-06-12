# Research: sources/pahole/dwarf_loader.c

## Purpose

`dwarf_loader.c` is the DWARF debug-format backend for the pahole/dwarves type model. It opens ELF/DWARF data through libdwfl/libdw, walks compile units and type units, converts DIEs into the generic `struct cu`/`struct tag` graph declared in `dwarves.h`, then recodes DWARF references from raw DIE offsets into compact per-CU type/function/tag table IDs. It also finalizes layout-sensitive data such as bitfield byte sizes, endian-adjusted bit offsets, function parameter optimization flags, and Rust member ordering.

The file exports the `dwarf__ops` `debug_fmt_ops` instance used by the generic loader dispatcher in `dwarves.c`.

## Important APIs/Data Structures

- `struct dwarf_tag`: private prefix allocated before every public `struct tag`. It stores DWARF offsets for the tag itself, `DW_AT_type`, `DW_AT_abstract_origin`, `DW_AT_containing_type`, and `DW_AT_specification`, plus source declaration file/line and the final compact `small_id`.
- `struct dwarf_cu`: DWARF-private state attached to `cu->priv`. It owns hash tables for offset-to-tag lookup, a type-unit link, and a `last_type_lookup` cache.
- `struct dwarf_cus`: shared state for processing all compile units in one module, including the `Dwfl_Module`, `Dwarf`, `Elf`, file name, build id, type-unit CU, current offset, and worker status.
- `dwarf__ops`: backend vtable with `.name = "dwarf"`, `.load_file = dwarf__load_file`, DWARF declaration-info callbacks, custom tag allocation/free, and CU cleanup.
- DIE constructors such as `base_type__new`, `class_member__new`, `function__new`, `die__create_new_class`, `die__create_new_enumeration`, and `die__create_new_subroutine_type`.
- Recoding functions such as `tag__recode_dwarf_type`, `namespace__recode_dwarf_types`, `ftype__recode_dwarf_types`, `lexblock__recode_dwarf_types`, and `cu__recode_dwarf_types`.
- Worker queue types `enum job_type`, `struct cu_processing_job`, and the static `cus_processing_queue`.

## Control Flow

1. `dwarf__load_file()` validates configurable hash-table sizing, initializes libelf, opens the file, and calls `cus__process_file()`.
2. `cus__process_file()` creates a `Dwfl`, reports the file offline, installs `dwarf_loader__exit()` on the `cus`, and iterates modules through `cus__process_dwflmod()`.
3. `cus__process_dwflmod()` obtains the module's `Elf` and `Dwarf` handles and delegates real work to `cus__load_module()`.
4. `cus__load_module()` first loads `.debug_types` into a special type CU via `__cus__load_debug_types()`. It then either merges CUs in `cus__merge_and_process_cu()` for LTO/ref_addr-style DWARF, or processes normal CUs through the multithreaded `dwarf_cus__process_cus()` path.
5. Normal CU processing creates decode tickets (`JOB_DECODE`) and workers. Workers decode CUs in parallel with `dwarf_loader__decode_next_cu()`, then enqueue ordered `JOB_STEAL` jobs so `conf_load.steal` sees CUs in source order.
6. Each CU is decoded by `die__process_and_recode()`: `die__process()` validates the unit DIE and walks top-level children through `die__process_unit()`, and then `cu__recode_dwarf_types()` converts all raw DWARF references to compact IDs.
7. Finalization calls `cu__finalize()`, which caches member byte sizes, normalizes bitfield offsets, and sorts Rust members by offset.

## Dependencies

- External libraries: libelf, elfutils libdwfl/libdw, pthreads, libc file and directory APIs.
- Internal headers: `config.h`, `list.h`, `dwarves.h`, `dutil.h`, and `hash.h`.
- DWARF/libdw APIs include `dwarf_nextcu`, `dwarf_next_unit`, `dwarf_offdie`, `dwarf_offdie_types`, `dwarf_child`, `dwarf_siblingof`, `dwarf_attr`, `dwarf_formref_die`, `dwarf_getlocation`, `dwarf_getlocations`, `dwarf_ranges`, and `dwarf_tag_name`.
- ELF/libdwfl APIs include `dwfl_begin`, `dwfl_report_offline`, `dwfl_getmodules`, `dwfl_module_getelf`, `dwfl_module_getdwarf`, `dwfl_module_build_id`, `gelf_getehdr`, and note/section readers.

## Integration Points

- The public integration point is `dwarf__ops`, consumed by `debug_fmt_table` in `dwarves.c`.
- All allocated tags are inserted into `cu` tables using `cu__add_tag()` or `cu__table_add_tag()` from `dwarves.c`; DWARF offset lookup uses separate private hash tables until recoding.
- The loader respects `struct conf_load`: `nr_jobs`, `steal`, `early_cu_filter`, address-info loading, inline/label skipping, BTF annotation skipping, bitfield fixups, reproducibility knobs, and hash sizing.
- LLVM annotations named `btf_decl_tag` and `btf_type_tag` are converted into annotation lists or chained BTF type-tag pointer tags for later BTF/C emission.
- Architecture-specific register metadata feeds function prototype quality flags used by downstream BTF generation and diagnostics.

## Risks

- Recoding depends on complete hash coverage. Missing DIE references are logged but usually do not abort, so downstream consumers may see unresolved or void-like types.
- `libdw__lock` serializes known unsafe libdw location operations, but the file still processes many CUs concurrently and relies on careful queue ordering and shared `dwarf_cus` locking.
- The private `struct dwarf_tag` prefix makes allocation/free paths format-sensitive; using generic allocation on DWARF tags would break `tag__dwarf()` pointer arithmetic.
- Bitfield handling is architecture/endian sensitive and includes compatibility paths for DWARF4 `DW_AT_bit_offset` and DWARF5 `DW_AT_data_bit_offset`.
- The LTO merge path adjusts hash sizing globally and combines multiple CUs into one CU, which changes memory pressure and name/type collision behavior.
- Some DWARF tags are explicitly unsupported or partially ignored, including call-site metadata, partial/skeleton units, imported units, ADA/Rust variant constructs, and several GNU template forms.

## Test/Build Signals

- Build requires elfutils/libdwfl, libelf, pthread support, and the DWARF constants guarded by compatibility `#ifndef` definitions.
- Useful runtime signals are stderr warnings for unsupported tags, missing type/abstract-origin/specification lookups, unhandled DWARF expression operations, skeleton/partial units, and CU decode failures.
- Concurrency-sensitive tests should exercise `conf_load.nr_jobs` values above one and verify deterministic CU stealing/order.
- Layout tests should include DWARF4 and DWARF5 bitfields, little- and big-endian objects, LTO/ref_addr DWARF, `.debug_types`, LLVM BTF annotations, optimized function parameters, Rust CUs, and missing/filtered CUs.
