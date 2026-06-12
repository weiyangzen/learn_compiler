# Research: sources/newlib-cygwin/winsup/utils/dumper.h

## Purpose

`dumper.h` declares the internal data model and public class interface used by Cygwin's process core dumper. It separates the entity list and dumper method declarations from the Win32/BFD implementation in `dumper.cc`.

## Important APIs and Data Structures

`process_mem_region` stores a base pointer and size for a dumpable memory range. `process_thread` stores a thread ID, thread handle, and captured `CONTEXT`. `process_module` stores a module base address and module name. `process_entity` wraps those variants with a `process_entity_type`, a BFD `asection *`, and a linked-list pointer.

The `dumper` class owns target process metadata, process handle, linked-list head/tail, output filename, BFD core handle, optional status section, and counters for memory, module, and thread entities. It exposes `sane`, `collect_process_information`, `print_core_section_list`, `init_core_dump`, `prepare_core_dump`, and `write_core_dump`.

## Control Flow

This header does not execute logic, but it defines the lifecycle expected by `dumper.cc`: construct a `dumper`, verify `sane`, collect process information, prepare BFD sections, and write the core dump. Private helpers add entities, collect memory sections, and dump each entity type.

## Dependencies

The header includes `<windows.h>` and assumes BFD types such as `bfd` and `asection` are already visible from implementation includes. It declares external helpers `deb_printf` and `psapi_get_module_name`, plus the external `verbose` flag.

## Integration Points

The primary integration is with `dumper.cc`. Consumers must compile this header in a context where BFD declarations are available before or through adjacent includes. The Win32 `CONTEXT` field means architecture-specific thread context layout is part of the generated note data contract.

## Risks

The header exposes raw pointers and handles without ownership annotations, so memory and handle lifetime must be inferred from implementation. `PAGE_BUFFER_SIZE` is defined here and again in `dumper.cc`, creating a duplicated constant. The header is tightly coupled to BFD and Win32 types, making it unsuitable as a generic interface outside the Cygwin utility build.

## Test and Build Signals

Build signals are mostly compile-time: `dumper.cc` must see matching declarations for BFD, Win32 `CONTEXT`, and `psapi_get_module_name`. Structural tests are indirect through successful core dumps containing memory, thread, and module entities.
