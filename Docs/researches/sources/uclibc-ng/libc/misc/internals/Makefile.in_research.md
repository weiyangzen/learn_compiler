# Research: sources/uclibc-ng/libc/misc/internals/Makefile.in

## Purpose
`Makefile.in` controls low-level libc internal objects, startup ordering, static PIE relocation, flat shared-library init/fini helpers, and errno/version/tempname support.

## Important APIs/Data Structures
- `CSRC-y includes tempname.c`, `errno.c`, `h_errno.c`, `location accessors`, `parse_config.c`, `and version.c`.
- `CFLAGS-__uClibc_main.c := $(SSP_DISABLE_FLAGS)` and `CFLAGS-reloc_static_pie.c := $(SSP_DISABLE_FLAGS) -DL_rcrt1` tune sensitive startup code.
- `libc-shared-y`, `libc-static-y`, `and libc-nomulti-y place __uClibc_main` deliberately.
- `libc-static-$(UCLIBC_FORMAT_FLAT_SEP_DATA)`, `libc-static-$(UCLIBC_FORMAT_SHARED_FLAT)`, `and libc-static-$(STATIC_PIE)` add specialized startup objects.
- `CLEAN_libc/misc/internals removes o`, `os`, `and oS` objects.

## Control Flow
The make logic first adds common internal objects to libc. It then injects `__uClibc_main` into shared and static lists with special ordering so static links do not accidentally pull pthread functions. Optional blocks add shared-flat and static-PIE support according to configuration symbols.

## Dependencies
- uClibc build symbols `UCLIBC_FORMAT_SHARED_FLAT`, `UCLIBC_FORMAT_FLAT_SEP_DATA`, `and STATIC_PIE`.
- The listed internal C and header files.
- Top-level object classes `libc-y`, `libc-shared-y`, `libc-static-y`, `and libc-nomulti-y`.
- Stack protector disable flags for early runtime code.

## Integration Points
- Defines the core runtime startup object ordering used before application `main` runs.
- Bridges architecture/startup formats to optional flat and static PIE helper code.
- Exports foundational libc state such as errno, h_errno, tempname helpers, config parsing, and version strings.

## Risks
- Link order is explicitly important; moving `__uClibc_main.o` later can pull thread objects into single-threaded static binaries.
- Enabling SSP in early startup or relocation code can reference runtime state before it exists.
- Flat and static PIE conditionals must match architecture/runtime support or boot-time relocation and constructors fail.

## Test/Build Signals
- Static builds should place `__uClibc_main.o` before the previous `libc-static-y` contents.
- Shared-flat configurations should produce the `shared_flat_*` objects in the relevant shared/static lists.
- Static PIE builds should compile `reloc_static_pie.o` with `-DL_rcrt1` and stack protector disabled.
- Clean should remove object, shared-object, and special shared object suffixes.
