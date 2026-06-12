# Research: sources/valgrind/coregrind/m_ume/elf.c

## Purpose

`m_ume/elf.c` implements user-mode executable loading for ELF programs on Linux, Solaris, and FreeBSD. It validates ELF headers, maps executable and interpreter `PT_LOAD` segments into the client address space, derives initial execution metadata, handles stack permissions, and performs architecture-specific ELF checks.

## Important APIs and Data Structures

- `VG_(match_ELF)(hdr, len)` detects ELF files by magic.
- `VG_(load_ELF)(fd, name, info)` is the loader entry point used by UME dispatch.
- `struct elfinfo` stores the ELF header, program-header array, and backing file descriptor.
- `readelf()` reads and validates the ELF header/program headers against Valgrind's configured word size, endianness, machine type, executable type, and program-header size.
- `mapelf()` maps `PT_LOAD` segments, including file-backed pages and anonymous zero-filled BSS tails.
- `arch_elf_pt_proc()` and `arch_check_elf()` are Linux architecture hooks; the MIPS implementation validates ABI flags and FP-mode compatibility.
- `check_mmap()` converts failed address-space-manager mappings into user-facing diagnostics and exits.

## Control Flow

`VG_(load_ELF)()` first reads the main executable and chooses a base address. Fixed executables use their ELF virtual addresses, while PIE/`ET_DYN` executables can use `info->exe_base` or an advisory client mapping address. The first program-header pass records `phnum`, entry, program-header address, executable min/max address, stack protection, Solaris tracing metadata, processor-specific checks, and interpreter information from `PT_INTERP`.

If an interpreter is present, the loader opens it, validates it through `readelf()`, scans its headers for load size and architecture-specific constraints, and later requests an advisory address for it. After architecture final checks, the executable range is validated against any caller-specified acceptable range, the main executable is mapped with `mapelf()`, and the interpreter is mapped if present.

The final initial IP is the interpreter entry for dynamically linked programs or the executable entry for static programs. PPC64 has special TOC handling. The loader fills `ExeInfo` fields such as `entry`, `init_ip`, `init_toc`, `phdr`, `phnum`, `brkbase`, `exe_base`, `exe_end`, `interp_offset`, stack protections, and Solaris-specific fields, then duplicates the executable fd into `VG_(cl_exec_fd)` for debugger integration.

## Dependencies

The file depends on ELF system headers, Valgrind platform constants (`VG_ELF_CLASS`, `VG_ELF_DATA2XXX`, `VG_ELF_MACHINE`), client address-space mapping APIs, syscall wrappers, client-state globals, machine/VEX architecture information, `pub_core_ume.h`'s `ExeInfo`, and `priv_ume.h` declarations. Solaris and MIPS blocks depend on platform-specific `vki` constants and structures.

## Integration Points

`m_ume/main.c` selects this loader for ELF files through `exe_handlers`. The loaded `ExeInfo` feeds process image setup, stack construction, auxiliary vector creation, debugger support, and initial scheduler state. The address-space manager owns all client mappings created here. MIPS FP-mode state is written into `info->arch_elf_state` for later startup behavior.

## Risks

Loader behavior must match kernel ELF semantics closely enough for real programs. PIE placement is heuristic and can collide if advisory assumptions are invalidated. Segment rounding, BSS zeroing, and protection handling must preserve page semantics. Interpreter names are trusted after reading `PT_INTERP`; failures can exit directly. Architecture-specific MIPS FP checks reject unsupported ABI combinations and are sensitive to kernel/VEX capability assumptions. Several error paths return generic `ENOEXEC` or exit, so diagnostics can be coarse.

## Test and Build Signals

Build signals include clean compilation for Linux, Solaris, and FreeBSD targets across 32-bit and 64-bit word sizes, plus MIPS-specific ABI builds. Runtime signals include successful execution of static ELF, dynamically linked ELF, PIE, non-executable-stack metadata, large BSS segments, interpreter load failures with useful diagnostics, correct `VG_(cl_exec_fd)` duplication, and architecture-specific rejection of incompatible ELF files.
