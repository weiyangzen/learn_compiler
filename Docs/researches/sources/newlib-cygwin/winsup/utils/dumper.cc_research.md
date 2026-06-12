# Research: sources/newlib-cygwin/winsup/utils/dumper.cc

## Purpose

`dumper.cc` implements Cygwin's `dumper` utility, which attaches to a running Win32 process and writes a BFD-backed ELF core file containing readable process memory, thread context notes, and loaded module notes.

## Important APIs and Data Structures

The `dumper` class owns the target PID, optional active TID, process handle, output filename, BFD object, status section pointer, and a linked list of `process_entity` records declared in `dumper.h`. Entities are typed as memory regions, threads, or modules and later become core sections.

The core-writing path uses libbfd APIs such as `bfd_init`, `bfd_openw`, `bfd_set_format`, `bfd_make_section`, `bfd_record_phdr`, and `bfd_set_section_contents`. Process inspection uses Win32 debug APIs including `OpenProcess`, `DebugActiveProcess`, `WaitForDebugEvent`, `ContinueDebugEvent`, `GetThreadContext`, `VirtualQueryEx`, `ReadProcessMemory`, `QueryWorkingSetEx`, and `DebugActiveProcessStop`.

## Control Flow

`main` parses `--nokill`, `--verbose`, `--quiet`, and version/help options, converts the requested filename to a Windows basename, constructs `<basename>.core`, and creates a `dumper`. The constructor opens the process and initializes the output BFD target.

`collect_process_information` attaches as a debugger and consumes debug events. Create-process and create-thread events add thread/module entities; load-DLL events add module entities. On an exception event, it collects readable memory regions, prepares core sections, writes contents, and then exits the debug loop. If `--nokill` is set, it detaches; otherwise the debuggee terminates on dumper exit due to debugger semantics.

`collect_memory_sections` walks the virtual address space with `VirtualQueryEx`, skips no-access, guard, uncommitted, and shared or read-only image regions, verifies readability, and coalesces adjacent regions. `prepare_core_dump` converts entities into `.mem/N` load sections and `.note/N` note sections. `write_core_dump` dispatches each entity to `dump_memory_region`, `dump_thread`, or `dump_module`.

## Dependencies

This file depends on libbfd, ELF note definitions, Cygwin `sys/procfs.h` Win32 note structures, Cygwin path conversion, `psapi`, and Windows debugging APIs. It includes compatibility macros for older and newer BFD section accessors.

## Integration Points

`dumper.cc` integrates directly with `dumper.h` for entity definitions and external declarations, with `psapi_get_module_name` for module naming, and with Cygwin/GDB expectations for `NT_WIN32PSTATUS` notes. The generated core format depends on the target architecture branch selecting `elf64-x86-64` or `elf64-aarch64`.

## Risks

Attaching as a debugger is invasive and can terminate the target unless `--nokill` succeeds. Memory selection intentionally skips shared image pages, so the dump is optimized but not a full address-space snapshot. The BFD architecture setup uses `bfd_arch_i386` even after selecting an ELF64 target, which should be checked against BFD expectations for supported architectures. Several allocations and handles in entity lists are not comprehensively freed before process exit. Privilege failures, protected processes, and racing process exit are expected operational failure modes.

## Test and Build Signals

Build validation requires libbfd headers/libraries, Cygwin procfs note definitions, and PSAPI. Runtime checks should cover dumping a simple live process, verbose section listing, `--nokill` detach behavior, exception-triggered dump completion, readable memory contents in `.mem` sections, and GDB or objdump recognition of thread and module notes.
