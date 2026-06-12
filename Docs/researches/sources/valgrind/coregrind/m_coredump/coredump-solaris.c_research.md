# Research: sources/valgrind/coregrind/m_coredump/coredump-solaris.c

## Purpose
This file generates Solaris ELF core files. It writes client memory mappings plus both old-style and new-style Solaris process/thread note sections so tools such as gdb and mdb can inspect the crashed client.

## Important APIs and Data Structures
- The exported API is `VG_(make_coredump)(ThreadId tid, const vki_siginfo_t *si, ULong max_size)`.
- `note_t` is a packed linked-list node containing an ELF note header, fixed `"CORE"`-style name storage, and variable descriptor data.
- Segment helpers `may_dump` and `should_dump` select anonymous, shared-memory, and non-device file-backed client mappings.
- Fill helpers produce ELF headers, program headers, zero section headers, process notes, thread notes, register sets, FPU sets, extended register sets, credentials, privileges, UTS name, zone name, auxv, and core content.
- `write_part`, `write_notes`, `note_size`, `notes_size`, and `free_notes` manage output and note storage.

## Control Flow
- The implementation is compiled only under `VGO_solaris`.
- `VG_(make_coredump)` chooses an exclusive output filename based on `vgcore` or expanded `--log-file`.
- It snapshots client segments and counts two note program headers plus dumpable mappings.
- It constructs old-style notes (`NT_PRPSINFO`, platform, auxv, and per-thread old notes), with the faulting thread arranged first.
- It constructs new-style notes (`NT_PSINFO`, `NT_PSTATUS`, platform, auxv, UTS, credentials, content, privileges, privilege info, zone name, and per-thread new notes).
- It lays out two PT_NOTE sections followed by PT_LOAD mappings, applies `max_size` at segment-content selection time, writes headers/notes/segments, and frees all temporary lists and arrays.

## Dependencies
- Depends on Valgrind core address-space, coredump, debug log, file, process, machine, malloc, options, syscall, thread-state, XArray, and client-state APIs.
- Uses Solaris VKI structures and syscalls including `SYS_getuid`, `SYS_getgid`, `SYS_zone`, `SYS_systeminfo`, and scheduling/process metadata calls.
- Uses LibVEX register accessors for x86 and amd64 guest state.

## Integration Points
- Crash handling calls this through the common coredump API on Solaris.
- The address-space manager supplies client mappings; `VG_(client_auxv)` and argument globals supply process metadata.
- Debuggers consume the paired old/new note sections and rely on the faulting thread appearing first.
- Solaris zone, privilege, and credential information are included to match native core expectations.

## Risks
- Solaris note ABIs are broad; structure-size or field mismatches can produce debugger-incompatible cores.
- Extended-register dumping is conditional and contains a duplicated YMM0 check while omitting YMM8 in the visible predicate, which is a potential coverage bug.
- `count_auxv` assumes `VG_(client_auxv)` is valid and null-terminated.
- `max_size` can omit segment bytes while still describing mappings.
- The file has many architecture and OS constants; portability depends on VKI definitions staying synchronized.

## Test and Build Signals
- Solaris x86 and amd64 builds are the primary compile signal.
- Crash tests should inspect both old and new note sections, faulting-thread ordering, register/FPU values, auxv, zone, credential, and privilege notes.
- Tests should cover core filename collision sequencing, `max_size` truncation, and write failure diagnostics from `write_part`.
