# Research: sources/pahole/dwarves.h

## Purpose

`dwarves.h` is the central public model and API declaration header for the pahole/dwarves code in this subset. It defines load/print configuration, compile-unit containers, generic tag/type/function/class data structures, traversal macros, debug-format operation hooks, and most public lookup, formatting, layout, and lifecycle functions.

The header is the contract between loaders such as `dwarf_loader.c`, generic implementation in `dwarves.c`, emitters such as `dwarves_emit.c`, and higher-level tools.

## Important APIs/Data Structures

- `struct conf_load`: load-time policy and feature flags, including `steal`, `early_cu_filter`, `nr_jobs`, BTF-related skip/encode options, address-info loading, reproducible build behavior, hash sizing, and output config linkage.
- `struct conf_fprintf`: formatting and emission hints such as prefixes/suffixes, indentation, cacheline settings, array flattening, C/C++ presentation choices, declaration-info display, atomic typedef skipping, and error suppression.
- `struct debug_fmt_ops`: backend vtable for format-specific initialization, loading, declaration metadata, tag allocation/free, CU deletion, and alignment-info capability.
- `struct cu` and opaque `struct cus`: compile-unit state and collection state. `cu` contains tag/type/function pointer tables, top-level tag lists, function rbtree, libdwfl/ELF handles, build-id data, architecture flags, language, and change/accounting counters.
- Base tag hierarchy: `struct tag`, `struct namespace`, `struct type`, `struct class`, `struct base_type`, `struct array_type`, `struct string_type`, and `struct enumerator`.
- Function and scope hierarchy: `struct ftype`, `struct function`, `struct parameter`, `struct lexblock`, `struct inline_expansion`, `struct label`, `struct variable`, and `struct constant`.
- Annotation-related structures: `struct llvm_annotation`, `struct btf_type_tag_type`, `struct btf_type_tag_ptr_type`, and `struct attributes`.
- Iteration macros for CUs, types, structs, unions, enumerations, functions, variables, namespace tags, function parameters, and class/type members.

## Control Flow

The header encodes the expected object model. Loaders allocate tags, populate fields, add them to CU tables, and later recode `tag.type` into `type_id_t` indexes. Consumers retrieve entries with `cu__type()`, `cu__tag()`, or `cu__function()` and then use tag predicates plus casting helpers such as `tag__type()`, `tag__class()`, `tag__function()`, and `tag__base_type()`.

Traversal is macro-driven. CU-level macros iterate pointer tables; namespace/type/function macros iterate embedded `list_head` collections. Recursive operations are implemented in `dwarves.c`, but the traversal contracts are declared here.

Formatting and emission flow through `tag__fprintf()`, type-specific `__fprintf` functions, and `conf_fprintf`. Loading flow starts at `cus__load_file()`/`cus__load_files()` and is delegated to debug-format backends through `debug_fmt_ops`.

## Dependencies

- External headers: `stdbool.h`, `stdint.h`, `stdio.h`, `obstack.h`, `dwarf.h`, `elfutils/libdwfl.h`, `linux/types.h`, and `sys/types.h`.
- Internal headers: `dutil.h`, `list.h`, and `rbtree.h`.
- The data model assumes DWARF tag constants even when data comes from other formats such as BTF or CTF.
- Weak libbpf declarations allow optional use of newer BTF APIs without hard requiring those symbols at link/load time.

## Integration Points

- `dwarf_loader.c` fills nearly every structure declared here and installs `dwarf__ops` as `cu->dfops`.
- `dwarves.c` implements the lifecycle, traversal, lookup, layout, and loader-dispatch declarations.
- `dwarves_emit.c` uses `struct type`, `struct base_type`, `struct ftype`, `struct conf_fprintf`, traversal macros, and print helpers to emit C type definitions.
- Other format backends use the same tag/type/function model by implementing `debug_fmt_ops`.
- Tools can configure loading through `conf_load` and pretty-printing through `conf_fprintf` without depending on one debug format.

## Risks

- Many structures are cast from `struct tag *` by convention. The first field must remain compatible for derived structures, and incorrect tag predicates before casts can cause invalid interpretation.
- Iteration macros often assume non-null pointer tables and list membership; callers must avoid mutating lists during non-safe iteration.
- Bitfields in structures such as `struct tag`, `struct type`, `struct function`, and `struct class_member` are compact but can be sensitive to ABI/compiler layout if persisted or shared across boundaries.
- `type_id_t` is 32-bit because BTF can exceed 65535 types; callers that store ids in narrower fields risk truncation.
- Header-level compatibility definitions for DWARF constants and weak BTF APIs imply that build behavior can vary across installed library versions.

## Test/Build Signals

- A successful build proves availability of DWARF/libdwfl, Linux types, obstack support, and internal list/rbtree APIs.
- API compatibility tests should compile all backends and emitters against this header because it is the shared contract.
- Structural tests should exercise tag predicates/casts, traversal macros, type id 0 as void, namespace shared-tags behavior, BTF annotation chains, template parameter packs, and `conf_load`/`conf_fprintf` flag combinations.
