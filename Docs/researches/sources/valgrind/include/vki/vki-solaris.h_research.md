# Research: sources/valgrind/include/vki/vki-solaris.h

## Purpose
This header is Valgrind's Solaris kernel-interface adapter. It maps Solaris system headers, constants, types, register layouts, signal contexts, procfs/core-note structures, and syscall-facing ABI names into Valgrind's `vki_` namespace so coregrind and syscall wrappers can reason about Solaris without including raw platform names everywhere.

## Important APIs/Data Structures
The file defines page constants, base typedef aliases such as `vki_uint32_t`, `vki_size_t`, `vki_pid_t`, and many `VKI_` constants for files, signals, sockets, IPC, mmap, procfs, doors, privileges, zones, terminals, Trusted Extensions, and ELF notes. It contains Solaris-specific structures including `sysv_ucontext`, `ucred_s`, `vki_elf_prpsinfo`, `vki_elf_prstatus`, and architecture-specific `vki_sigframe` variants. Macros such as `VKI_UC_GUEST_CC_OP`, `VKI_UC_SIGNO`, and related context fields reserve locations inside ucontext/fp save areas for Valgrind guest state.

## Control Flow
There is no runtime control flow; preprocessor conditionals select architecture and OS-version shapes. Most entries are direct aliases to Solaris symbols, while selected structures are copied or wrapped when Valgrind needs stable layout knowledge independent of libc naming.

## Dependencies
This header depends on the Solaris platform headers already being available through Valgrind's include setup. It also depends on Valgrind base integer types such as `UWord` and on architecture macros that choose i386 versus amd64 register and signal-frame definitions.

## Integration Points
Solaris syscall wrappers, signal delivery/restoration code, scheduler/thread handling, core-file readers, and procfs support use these `vki_` names. The ucontext macros are particularly important to Valgrind's signal machinery because they carry guest condition-code metadata through Solaris signal frames.

## Risks
The main risk is ABI drift: many definitions are aliases to host Solaris headers, while others are hand-modeled. A wrong register index, ucontext scratch slot, signal number, ioctl value, or structure padding field can corrupt signal handling or syscall marshalling. The file also has a broad surface, so unrelated Solaris subsystems can be affected by small alias changes.

## Test/Build Signals
Compilation of Solaris Valgrind targets is the first signal because this header is included widely. Runtime signals include Solaris signal tests, thread/LWP tests, filesystem and ioctl syscall tests, procfs/core handling, and any platform tests that exercise zones, doors, privileges, or terminal handling. No standalone test is defined in this file.
