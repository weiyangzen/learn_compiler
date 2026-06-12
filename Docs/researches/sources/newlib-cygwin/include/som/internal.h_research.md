# Research: sources/newlib-cygwin/include/som/internal.h

## Purpose
Defines host-side internal SOM representations used after external byte records have been decoded by BFD.

## Important APIs/Data Structures
Structures include `som_clock`, `som_header`, `som_aux_id`, `som_string_auxhdr`, `som_name_pt`, `som_compilation_unit`, `som_exec_auxhdr`, `som_space_dictionary_record`, `som_subspace_dictionary_record`, and `som_lst_header`. Fields use host integer types such as `unsigned int`, `bfd_vma`, and `file_ptr`.

## Control Flow
External SOM bytes are read into external structs, converted into these internal structs, processed by linker/object code, then potentially converted back for output.

## Dependencies
Relies on BFD types (`bfd_vma`, `file_ptr`) supplied by including context. It does not include BFD headers directly.

## Integration Points
SOM BFD backend code uses this as the in-memory counterpart to `som/aout.h` and `som/lst.h`.

## Risks
Because BFD types are assumed, include order matters. Internal layouts are not file ABI and should not be used for direct disk I/O. Width mismatches can affect 32/64-bit host builds.

## Test/Build Signals
Tests should compare decoded internal values against external fixtures and validate host-width builds. Backend builds catch missing BFD type definitions.
