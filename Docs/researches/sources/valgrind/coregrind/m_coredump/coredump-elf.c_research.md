# Research: sources/valgrind/coregrind/m_coredump/coredump-elf.c

## Purpose
This file generates ELF core files for Linux and FreeBSD targets. It captures client memory segments plus per-thread register and floating-point state in ELF program headers and note records.

## Important APIs and Data Structures
- The exported API is `VG_(make_coredump)(ThreadId tid, const vki_siginfo_t *si, ULong max_size)`.
- `ESZ(x)` maps ELF structures to 32-bit or 64-bit forms based on `VG_WORDSIZE`.
- `struct note` stores linked-list ELF notes containing an `Nhdr`, name, and descriptor payload.
- Important helpers include `may_dump`, `should_dump`, `fill_ehdr`, `fill_phdr`, `fill_prpsinfo`, `fill_prstatus`, `fill_fpu`, optional `fill_xfpu`, `dump_one_thread`, and `make_elf_coredump`.

## Control Flow
- `VG_(make_coredump)` delegates to `make_elf_coredump`.
- The writer chooses a basename from `--log-file` expansion or `vgcore`, then opens an exclusive `vgcore.<pid>` or sequenced variant.
- It snapshots client segment starts for file, anonymous, and shared-memory client mappings, then counts dumpable mappings.
- It creates note records for all live threads, adding the faulting thread last to the head-linked list so it appears first to debuggers.
- It adds process info, computes total note size, builds the PT_NOTE and PT_LOAD program headers, and omits segment contents that would push the file beyond `max_size`.
- It writes the ELF header, program headers, notes, and selected memory segment bytes, then frees temporary allocations.

## Dependencies
- Depends on core address-space helpers, coredump API, machine and thread state, VKI ELF/process structures, file I/O, allocation, client state, and options.
- Uses LibVEX guest-state accessors to populate architectural flags and registers.
- Architecture branches cover x86, amd64, PPC, ARM, ARM64, s390x, MIPS, nanoMIPS, RISC-V, and FreeBSD variants.

## Integration Points
- Crash handling calls `VG_(make_coredump)` when Valgrind needs to emit a client core.
- Address-space manager APIs provide dumpable mappings and metadata.
- Thread state arrays provide register/FPU values for `NT_PRSTATUS`, `NT_FPREGSET`, and related notes.
- Debuggers consume the generated ELF notes and PT_LOAD mappings.

## Risks
- Register and FPU mappings are architecture-specific and easy to drift from kernel ABI layouts.
- Android and nanoMIPS guards suppress some note types, so debugger behavior can differ by target.
- `max_size` truncation is applied at segment granularity and may create headers for mappings with zero file bytes.
- The code assumes writing mapped client memory from `seg->start` is safe after validating the selected segments.
- Some fields are marked as arbitrary or uncertain in comments, especially for PPC and ARM64 status values.

## Test and Build Signals
- Cross-architecture builds are essential because most logic is behind platform macros.
- Crash tests should confirm that a core file is created, named correctly, exclusive sequence fallback works, and debuggers identify the faulting thread.
- Core inspection should verify PT_NOTE records, PT_LOAD permissions, register values, and `max_size` behavior.
- FreeBSD-specific tests should check `"FreeBSD"` note naming expected by lldb.
