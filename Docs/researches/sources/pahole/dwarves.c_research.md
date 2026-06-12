# Research: sources/pahole/dwarves.c

## Purpose

`dwarves.c` implements the generic in-memory debug-info model used by pahole and related tools. It provides allocation helpers, CU/tag table management, lookup APIs, deletion logic, type-size and layout helpers, language filtering, loader dispatch across debug formats, vmlinux discovery, and global initialization/exit for registered debug-format backends.

This file is format-neutral for most operations, but it calls format-specific hooks through `struct debug_fmt_ops` when allocating tags, freeing tags, deleting CUs, or loading files.

## Important APIs/Data Structures

- Allocation helpers: `cu__malloc`, `cu__zalloc`, `cu__free`, `cu__tag_alloc`, and `cu__tag_free`.
- CU collection APIs: `cus__new`, `cus__delete`, `cus__add`, `cus__remove`, `cus__for_each_cu`, `cus__load_file`, `cus__load_files`, and `cus__load_dir`.
- CU table APIs: `cu__new`, `cu__delete`, `cu__add_tag`, `cu__table_add_tag`, `cu__type`, `cu__tag`, `cu__function`, and `cu__table_nullify_type_entry`.
- Lookup APIs: `cu__find_type_by_name`, `cus__find_type_by_name`, `cu__find_struct_by_name`, `cus__find_struct_by_name`, `cu__find_function_by_name`, and `cu__find_function_at_addr`.
- Layout/type helpers: `tag__size`, `tag__follow_typedef`, `tag__strip_typedefs_and_modifiers`, `class__find_holes`, `class__infer_packed_attributes`, `union__infer_packed_attributes`, `tag__natural_alignment`, and flexible-array detectors.
- Loader registry: `debug_fmt_table` lists `dwarf__ops`, `btf__ops`, and `ctf__ops`.
- Kernel discovery helpers: `vmlinux_path__btf_filename`, `vmlinux_path__find_running_kernel`, build-id readers, and debuginfod-cache path construction.

## Control Flow

CU lifecycle starts in `cu__new()`, which initializes allocation mode, names, pointer tables, the reserved void type entry at type id 0, the function rbtree, tag lists, and build-id storage. Tags are added via `cu__table_add_tag()` or `cu__add_tag()`, which choose the target pointer table based on tag kind and insert functions into an address-indexed red-black tree.

Deletion flows through `cus__delete()` for all loaded CUs or `cu__delete()` for one CU. Tag-specific cleanup is dispatched by `tag__delete()`, which handles namespaces, classes, enumerations, function types, functions, lexical blocks, and template packs before calling the format-specific free hook.

Lookup flows are table or list scans. Name-based type and struct lookups iterate the CU type table and optionally skip declarations. Function address lookup uses the rbtree populated at insertion time, while collection-wide lookups lock the `cus` mutex and scan CUs.

Layout analysis runs after tags have been loaded. `class__find_holes()` computes byte holes, bit holes, pre-padding, and tail padding. Natural alignment and packed inference recursively inspect member types. `cu__for_all_tags()` recursively walks namespaces, function parameters, lexical blocks, and nested tags to support passes such as DWARF finalization.

File loading is dispatched by `cus__load_file()`. If `conf_load.format_path` is set, loaders are tried in that order; otherwise DWARF, BTF, and CTF are tried in table order. `cus__load_files()` loads explicit paths or falls back to the running kernel through BTF or vmlinux build-id matching.

## Dependencies

- External dependencies include libelf/GElf for ELF build-id parsing, pthread mutexes, POSIX filesystem APIs, `uname`, and DWARF language constants.
- Internal dependencies include `config.h`, `list.h`, `dwarves.h`, and `dutil.h`.
- The file expects external debug-format operation tables named `dwarf__ops`, `ctf__ops`, and `btf__ops`.
- It relies on list and rbtree infrastructure for ownership and indexing.

## Integration Points

- `dwarf_loader.c` and other loaders populate `struct cu` through `cu__add_tag()`/`cu__table_add_tag()` and provide format hooks via `cu->dfops`.
- Emission code in `dwarves_emit.c` uses lookup, traversal, type-size, alignment, and packed-inference helpers from this file.
- Tool-specific code can use `cu->tool_list`, tag tool nodes, `cus__for_each_cu()`, and `conf_load.steal` callbacks during loading.
- BTF/CTF/DWARF format selection is centralized here, so changes to loader order or `format_path` parsing affect all tools using `cus__load_file()`.
- Running-kernel discovery integrates with sysfs build-id notes, local vmlinux search paths, debuginfod cache layout, and `/sys/kernel/btf/vmlinux`.

## Risks

- `ptr_table__add()` performs pointer arithmetic on `void *` when zeroing newly allocated ranges; this depends on compiler extensions commonly accepted by GCC/Clang.
- `languages__parse()` reallocates with `nr_allocated` bytes instead of `sizeof(int) * nr_allocated`, which is a suspicious allocation-size risk if this code path is exercised heavily.
- Several functions return sentinel-like `(size_t)-1` from `tag__size()` on missing types, which can propagate as a very large size if callers do not treat it as an error.
- Recursive traversal and type-size resolution rely on loop checks but still depend on sane debug-info graphs.
- Collection locking protects CU list traversal, but callers that retain returned CU/tag pointers need to respect object lifetime outside the lock.
- vmlinux discovery assumes Linux sysfs/build-id conventions and may return errors when neither BTF nor matching vmlinux files are present.

## Test/Build Signals

- Build requires libelf, pthread, DWARF headers, list/rbtree utilities, and the external `dwarf__ops`, `btf__ops`, and `ctf__ops` symbols.
- Runtime diagnostics include unknown language messages, tag-not-found fatal errors, missing type-id prints, build-id parse errors, and generic load-file error reporting through `cus__fprintf_load_files_err()`.
- Important tests should cover loader fallback order, explicit `format_path`, directory loading, running-kernel fallback, language include/exclude filtering, function address lookup, CU add/remove locking, tag deletion, flexible arrays, packed inference, hole accounting, and missing type references.
