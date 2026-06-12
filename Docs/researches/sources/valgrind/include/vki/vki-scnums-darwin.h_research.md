# Research: sources/valgrind/include/vki/vki-scnums-darwin.h

## Purpose

`vki-scnums-darwin.h` defines Valgrind's Darwin syscall-number namespace. Darwin has multiple syscall classes and different 32-bit versus 64-bit kernel encodings, so this header gives Valgrind one internal 64-bit-style representation for Mach traps, Unix/BSD syscalls, machine-dependent calls, and diagnostic calls.

## Important APIs/Data Structures

- `VG_DARWIN_SYSCALL_CLASS_*` constants identify none, Mach, Unix, machine-dependent, and diagnostic classes.
- `VG_DARWIN_SYSCALL_CONSTRUCT_MACH()`, `VG_DARWIN_SYSCALL_CONSTRUCT_UNIX()`, `VG_DARWIN_SYSCALL_CONSTRUCT_MDEP()`, and `VG_DARWIN_SYSCALL_CONSTRUCT_DIAG()` build Valgrind syscall numbers by packing the class in the high byte and the syscall index in the lower 24 bits.
- `VG_DARWIN_SYSNO_INDEX()` and `VG_DARWIN_SYSNO_CLASS()` decode that packed representation.
- `VG_DARWIN_SYSNO_FOR_KERNEL()` converts the internal number back to a kernel-facing value; on `VGA_x86`, Mach traps become negative 32-bit-style trap numbers, while `VGA_amd64` leaves the packed value unchanged.
- `__NR_*` macros map Mach traps, Unix syscalls, machine-dependent calls, diagnostic calls, and several Linux-alike aliases such as `__NR_sched_yield`.

## Control Flow

This is a preprocessor-only interface. Inclusion first pulls in `config.h` and `<sys/syscall.h>`, then defines the common encoding helpers. Architecture conditionals select the kernel conversion rule and the valid machine-dependent syscall definitions. Darwin version conditionals add or rename syscall numbers for OS-specific kernel interfaces such as guarded Mach ports, `mach_msg2_trap`, `thread_get_special_reply_port`, and older `map_fd` handling.

## Dependencies

The header depends on `config.h` for architecture macros such as `VGA_x86` and `VGA_amd64`, and Darwin version macros such as `DARWIN_VERS` and `DARWIN_10_14`. It also depends on `<sys/syscall.h>` for the platform syscall naming context, though most exported Valgrind names are explicitly constructed in this file.

## Integration Points

Darwin syscall dispatch and wrappers include this header to compare intercepted syscall numbers against `__NR_*` names without handling raw trap encoding everywhere. The kernel conversion macro is an important integration point for code that forwards syscalls after Valgrind inspection. The generated constants must align with Darwin kernel trap tables and with Valgrind's Darwin platform headers.

## Risks

The biggest risk is encoding mismatch: using a raw Darwin number instead of the packed Valgrind form can route a syscall to the wrong wrapper. Version-gated definitions can silently compile out support for a syscall on an incorrectly configured build. The 32-bit x86 conversion is subtle because Mach trap numbers become negative for the kernel. Architecture errors intentionally fail compilation for unknown targets.

## Test/Build Signals

Build signals include successful Darwin x86 and amd64 compilation with the expected `DARWIN_VERS` settings. Runtime signals include correct syscall wrapper selection for Mach traps, Unix syscalls, and machine-dependent calls, plus correct pass-through behavior when `VG_DARWIN_SYSNO_FOR_KERNEL()` is used. Darwin version smoke tests around newer traps such as `mach_msg2_trap` are useful for detecting stale version gates.
