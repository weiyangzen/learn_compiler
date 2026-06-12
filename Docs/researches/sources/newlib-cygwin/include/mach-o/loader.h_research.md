# Research: sources/newlib-cygwin/include/mach-o/loader.h

## Purpose

`mach-o/loader.h` defines Mach-O logical constants used by BFD: file header magic values, CPU types/subtypes, file types, header flags, load command IDs, section types and attributes, symbol masks, data-in-code kinds, and thread-state flavors.

## Important APIs/Data Structures

Key enums include `bfd_mach_o_mach_header_magic`, `bfd_mach_o_cpu_type`, `bfd_mach_o_cpu_subtype`, `bfd_mach_o_filetype`, `bfd_mach_o_header_flags`, `bfd_mach_o_load_command_type`, `bfd_mach_o_section_type`, `bfd_mach_o_section_attribute`, `bfd_mach_o_data_in_code_entry_kind`, `bfd_mach_o_ppc_thread_flavour`, and `bfd_mach_o_i386_thread_flavour`. Macros include `BFD_MACH_O_CPU_IS64BIT`, `BFD_MACH_O_LC_REQ_DYLD`, section masks, symbol `n_type` masks, reference flags, weak/dead-strip bits, ARM Thumb definition bit, and indirect-symbol sentinel values.

## Control Flow

The header has no executable code. A Mach-O parser uses the magic enum to select 32-bit, 64-bit, and endian handling; CPU/filetype enums to select target behavior; load-command IDs to dispatch command parsing; section flags to classify section contents; and symbol masks to interpret `nlist` records.

## Dependencies

The file is standalone but designed to be used with external byte layouts from `mach-o/external.h` and target relocation constants from sibling headers. Consumers must convert raw file integers before comparing them to these constants.

## Integration Points

It is the core Mach-O vocabulary for BFD. Generic load-command parsing, section creation, symbol-table interpretation, architecture selection, dynamic-link metadata, code-signature lookup, and thread-state parsing all refer to these constants.

## Risks

Several flags share numeric bits depending on context, such as `BFD_MACH_O_N_DESC_DISCARDED` and `BFD_MACH_O_N_NO_DEAD_STRIP` or weak reference/definition bits. Load command values with `BFD_MACH_O_LC_REQ_DYLD` require masking or preserving the high bit correctly. Section type and attribute bits occupy different regions of one field and must be separated with the masks.

## Test/Build Signals

Build signals include successful inclusion across generic and architecture-specific Mach-O backends. Runtime signals include correct magic/endian detection, CPU-type matching for i386/x86-64/ARM/PowerPC, load-command dispatch for segment, symtab, dyld-info, code-signature, and main commands, and accurate symbol/section classification.
