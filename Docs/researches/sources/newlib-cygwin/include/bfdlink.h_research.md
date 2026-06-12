# Research: sources/newlib-cygwin/include/bfdlink.h

## Purpose
`bfdlink.h` is the public coordination header for BFD linker operations. It defines the link-time policy enums, the symbol hash-table model, the central `bfd_link_info` configuration object, callback hooks used by linker frontends, link-order records, and ELF version/dynamic-list helper structures.

## Important APIs/Data Structures
The major data structures are `bfd_link_hash_entry`, `bfd_link_hash_table`, `bfd_link_info`, `bfd_link_callbacks`, `bfd_link_order`, and `bfd_link_order_reloc`. Policy enums include `bfd_link_strip`, `bfd_link_discard`, `bfd_link_hash_type`, `bfd_link_common_skip_ar_symbols`, `report_method`, and `bfd_link_order_type`. Exported APIs include `bfd_link_hash_lookup`, `bfd_wrapped_link_hash_lookup`, `bfd_link_hash_traverse`, `bfd_link_add_undef`, `bfd_link_repair_undef_list`, `bfd_generic_link_read_symbols`, and `bfd_new_link_order`.

## Control Flow
The linker builds a `bfd_link_info` instance, attaches callback implementations, creates or receives a `bfd_link_hash_table`, then reads input BFD symbols into `bfd_link_hash_entry` records. Undefined and common symbols are chained through `undefs`; lookups may follow indirect or warning entries. During output construction, sections receive `bfd_link_order` chains that describe copied input sections, explicit data fills, or relocations against sections and symbols.

## Dependencies
This header relies on BFD core types such as `bfd`, `asection`, `bfd_vma`, `bfd_size_type`, `bfd_boolean`, `bfd_hash_table`, `bfd_hash_entry`, `bfd_reloc_code_real_type`, `flagword`, and `bfd_byte`. It also forward-declares ELF version and dynamic-list structures used by ELF-aware backends.

## Integration Points
Linker drivers provide `bfd_link_callbacks` implementations for diagnostics, archive extraction, multiple definitions, undefined symbols, relocation overflow, and map output. BFD backends consume `bfd_link_info` flags to decide executable/shared/relocatable behavior, symbol stripping, garbage collection, dynamic tags, RELRO, stack flags, relaxation, and PE/ELF-specific behavior.

## Risks
The hash entry union is memory-sensitive and type-dependent, so consumers must check `type` before reading union members. The undefined/common list intentionally keeps stale entries and requires readers to recheck symbol state. Many `bfd_link_info` fields are bitfields; ABI drift or uninitialized fields can change link behavior broadly.

## Test/Build Signals
Good signals are successful builds of linkers that include BFD, plus link tests covering undefined symbols, weak/common symbols, archive extraction, `--wrap`, section garbage collection, relocatable `-r` output, linker scripts with PHDRS, shared objects, PIE, and map-file callbacks.
