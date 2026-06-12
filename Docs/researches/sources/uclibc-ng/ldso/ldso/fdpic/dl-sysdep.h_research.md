# Research: sources/uclibc-ng/ldso/ldso/fdpic/dl-sysdep.h

## Purpose
Defines generic FDPIC sysdep macros for GOT initialization, function descriptors, load-address operations, symbol value conversion, and startup argument extensions.

## Important APIs/Data Structures
Defines `HAVE_DL_INLINES_H`, `INIT_GOT`, `struct funcdesc_value`, `DL_LOADADDR_TYPE`, `DL_RELOC_ADDR`, `DL_ADDR_TO_FUNC_PTR`, `DL_CALL_FUNC_AT_ADDR`, `DL_INIT_LOADADDR_*`, `DL_LOADADDR_UNMAP`, `DL_LIB_UNMAP`, `DL_LOOKUP_ADDRESS`, `DL_FIND_HASH_VALUE`, `and extra _dl_get_ready_to_run` parameters.

## Control Flow
The common loader uses these macros to initialize FDPIC GOT entries with resolver descriptor and module pointer, translate ELF virtual addresses through load maps, call init/fini through temporary descriptors, and return function descriptors from `dlsym` when appropriate.

## Dependencies
Depends on the generic FDPIC inline helpers, architecture `_dl_linux_resolve`, `__reloc_pointer`, `link.h`, and loader data structures.

## Integration Points
Specializes symbol lookup, relocation, startup, library unmapping, and address lookup for FDPIC ports.

## Risks
The macro layer assumes GOT slot layout `[resolver entry, resolver GOT, module]`. Function descriptor stabilization uses an empty asm barrier and depends on compiler behavior.

## Test/Build Signals
Build requires FDPIC ELF load-map types. Runtime validation includes init/fini calls through descriptors, `dlsym` function results, and lazy PLT calls.
