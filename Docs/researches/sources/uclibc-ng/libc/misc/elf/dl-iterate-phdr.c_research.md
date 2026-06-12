# Research: sources/uclibc-ng/libc/misc/elf/dl-iterate-phdr.c

## Purpose

`dl-iterate-phdr.c` implements GNU `dl_iterate_phdr`, allowing callers to iterate program headers for the main program and loaded shared objects.

## Important APIs/Data Structures

- Internal helper: `__dl_iterate_phdr(callback, data)` walks `_dl_loaded_modules` when shared objects are supported.
- Public API in static mode: `dl_iterate_phdr(callback, data)` reports the main program via `_dl_phdr`/`_dl_phnum`, then loaded modules.
- Public weak alias in shared mode: `weak_alias(__dl_iterate_phdr, dl_iterate_phdr)`.
- Data structure: `struct dl_phdr_info`.

## Control Flow

The shared-object helper iterates `_dl_loaded_modules`, fills `dl_phdr_info` from each `elf_resolve`, invokes the callback, and stops on nonzero callback return. In static mode, the public function first reports the main executable using `_dl_phdr` and `_dl_phnum`, then delegates to the helper for loaded modules.

## Dependencies

It depends on `<link.h>`, `<ldso.h>`, `__USE_GNU`, loader module lists, and architecture-specific address representations for FDPIC/DSBT handling.

## Integration Points

It exposes loader state to profiling, unwinding, backtrace, sanitizer, and runtime inspection code that uses `dl_iterate_phdr`.

## Risks

Callback reentrancy and loader list consistency are important. The static path depends on `_dl_aux_init` having initialized `_dl_phdr` and `_dl_phnum`. Architecture-specific `dlpi_addr` fields must match ABI expectations.

## Test/Build Signals

Build signals include availability only under `__USE_GNU`, weak aliasing in shared mode, and `libc-shared-y` use of `.oS`. Runtime tests can call `dl_iterate_phdr` and verify callback count and nonzero-stop behavior.
