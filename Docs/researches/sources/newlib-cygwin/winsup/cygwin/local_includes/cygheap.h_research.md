# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/cygheap.h

## Purpose

`cygheap.h` declares Cygwin's process-local cygheap state and the helper classes that manage objects allocated from that heap. It centralizes root/chroot state, user identity and impersonation tokens, current-working-directory caches, NSS/password/group caches, user heap boundaries, shared-region map metadata, TLS registration, and file-descriptor table helpers.

## Important APIs and Data Structures

- `incyheap(s)` tests whether an address lies in the cygheap range bounded by `cygheap` and `cygheap_max`.
- `_cmalloc_entry` is the allocator bookkeeping node for cygheap allocations.
- `cygheap_root` and `cygheap_root_mount_info` track chroot root paths in POSIX and native form.
- `cygheap_user` stores login names, Windows domain metadata, SIDs, UID/GID state, supplementary groups, and primary/impersonation token handles.
- `fcwd_access_t` and `cwdstuff` manage cached POSIX/Win32 CWD state and the fast CWD structure used by Windows.
- `cygheap_domain_info`, `cygheap_pwdgrp`, and `cygheap_ugid_cache` maintain domain, NSS, LDAP, pwd/grp, and NFS ID mapping state.
- `init_cygheap` is the main cygheap object, containing `fdtab`, `cwd`, `user`, signal actions, thread list, inode list, hooks, and installation-root strings.
- `cygheap_fdnew`, `cygheap_fdget`, and `cygheap_fdenum` are RAII-style wrappers around `cygheap->fdtab`.

## Control Flow

Startup calls `cygheap_init()`/`setup_cygheap()` to allocate and initialize `init_cygheap`. Runtime code accesses global state through `cygheap`, with `cwdstuff` guarding CWD reads and writes via `SRWLOCK`, `init_cygheap` guarding global heap state via `cygheap_protect`, and fd wrappers acquiring `fdtab` locks while finding, reading, or enumerating descriptors.

Identity changes flow through `cygheap_user`: login/environment accessors lazily derive values, token fields record external/internal/current impersonation state, and `deimpersonate()`/`reimpersonate()` bridge Cygwin setuid behavior to Windows token APIs. Fork and exec paths use `cygheap_fixup_in_child()`, fd-table fixups, TLS list operations, and hook state to reconcile inherited cygheap objects.

## Dependencies

The header depends on `clock.h`, `cygheap_malloc.h`, `pwdgrp.h`, Windows HANDLE/SRWLOCK/UNICODE_STRING types, SID/token APIs, `path_conv`, `fhandler_*` classes, `dtable`, signal structures, LDAP/user-info types, and Cygwin path and errno helpers.

## Integration Points

`cygheap.h` is a core local include for syscall, path, process, signal, fork/exec, fd, NSS, and identity code. It integrates the cygheap allocator with fd-table ownership, `/proc/<pid>/maps` shared-region reporting, user heap `sbrk`, chroot path checks, CWD export to native child processes, and TLS registration for signal delivery.

## Risks

Most structures are process-global and shared across fork/exec-sensitive code, so lock ordering and lifetime rules are critical. Token fields must be closed exactly once and kept consistent with impersonation state. `cwdstuff` reaches into undocumented Windows fast-CWD internals, which makes layout and OS-version assumptions risky. The fd wrappers depend on reference counts and destructor behavior; misuse can leak fhandlers, double-delete them, or unlock the fd table incorrectly.

## Test and Build Signals

Build signals include successful Cygwin DLL compilation with all consumers of `init_cygheap`, `dtable`, TLS, and fhandler declarations. Runtime signals include correct `chroot` path filtering, stable `getcwd`/native child CWD behavior, setuid/impersonation transitions, fork/exec fd inheritance, NSS lookups, `/proc/<pid>/maps` shared-region reporting, and no handle leaks under debug handle tracking.
