# Research: sources/valgrind/include/vki/vki-darwin.h

## Purpose

This header defines Valgrind's Darwin kernel-interface namespace. Unlike the Linux `vki` headers in this group, it includes Darwin system headers directly and maps native types, constants, structures, and ioctls into `vki_`/`VKI_` names. It covers file, memory, signal, socket, network, event, audit, spawn, workqueue, NECP, ulock, persona, and other Darwin-specific syscall surfaces.

## Important APIs and Data Structures

- Type remaps cover fixed-width integers, POSIX scalar types, filesystem types, socket structures, time structures, pthreads, malloc zones, Mach timebase info, resource limits, IPC, semaphores, mount/statfs, fd sets, sysctl, events, BPF, ucontext, termios, UUIDs, audit, AIO, spawn, and errno.
- Memory constants include Darwin VM memory tags, `VM_TAG_VALGRIND`, page size aliases, `VKI_PROT_*`, `VKI_MAP_*`, and version-gated `VKI_MAP_JIT`.
- Signal support defines an isomorphic array-based `vki_sigset_t`, custom `vki_sigaction_toK_t` and `vki_sigaction_fromK_t`, signal constants, signal-code constants, and ucontext flags.
- File control and ioctl surfaces include extensive `VKI_F_*`, tty, filio, sockio, BPF, DTrace, fsctl, AFP byte-range lock, and codesigning operation constants.
- Darwin-version-gated blocks add `AT_FDCWD`, newer fcntl operations, NECP structures/actions, CSR operations, ulock operations, and workqueue dispatch configuration.
- `vki_kpersona_info` models private persona information with packed v1 and v2 fields.

## Control Flow

There is no executable control flow, but preprocessing controls which ABI names exist. `_XOPEN_SOURCE` is set before including system headers to force declaration of Darwin ucontext details. Many definitions are conditional on `DARWIN_VERS`, so the compiled ABI surface changes by configured target release. The signal action split is a key flow contract: outgoing sigactions use a kernel form with a trampoline pointer, while incoming sigactions use a smaller user form.

## Dependencies

The header depends heavily on Darwin system headers such as `<sys/types.h>`, `<malloc/malloc.h>`, `<sys/time.h>`, `<sys/stat.h>`, `<sys/socket.h>`, `<net/if.h>`, `<sys/fcntl.h>`, `<sys/mman.h>`, Mach VM/time headers, `<sys/signal.h>`, resource/poll/IPC/sem/mount/select/sysctl/event/ptrace/tty/network/BPF/ucontext/audit/AIO/spawn headers, and more. It also depends on Valgrind-side types and macros such as `UInt`, `UWord`, `Int`, `HChar`, `DARWIN_VERS`, and Darwin version constants.

## Integration Points

This file is the central compatibility layer for Darwin syscall wrappers and platform code. It lets generic Valgrind code refer to `VKI_*` names while compiling against native Darwin headers. Integration points include mmap tagging as Valgrind memory, signal trampoline installation, Mach and BSD syscall argument decoding, network interface ioctls, kqueue/kevent support, workqueue operations, DTrace/BPF ioctls, NECP client operations, ulock wait/wake, posix spawn handling, and private persona syscalls.

## Risks

- Because it includes host system headers, the exact ABI surface can vary with SDK and target macros; consistency checks are important.
- The custom `vki_sigset_t` must remain isomorphic to native `sigset_t`; the comments explicitly rely on initial consistency checks.
- Several constants come from kernel or private headers rather than public SDK headers, increasing drift risk.
- Version-gated definitions can leave wrappers without constants when building for older targets.
- Direct macro remapping can collide with host macro names or expose SDK typos; examples such as `VKI_HW_AVAILCPU`/`VKI_HW_MAXID` depend on native identifiers being correct.
- Packed private structures such as `vki_kpersona_info` are sensitive to field order and alignment.

## Test and Build Signals

Build tests should compile Darwin configurations across supported `DARWIN_VERS` values and SDKs. Consistency tests should compare sizes, offsets, and values for `vki_sigset_t`, sigaction forms, page constants, stat/statfs aliases, socket/control-message macros, fcntl/ioctl constants, ucontext mapping, and persona/NECP structures. Runtime signals include successful mmap tagging, signal delivery through the custom trampoline form, fcntl and ioctl decoding, kqueue handling, network interface queries, BPF/DTrace ioctl paths where available, ulock operations on newer Darwin, posix spawn handling, and persona syscall decoding.
