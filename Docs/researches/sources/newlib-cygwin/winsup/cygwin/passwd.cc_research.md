# Research: sources/newlib-cygwin/winsup/cygwin/passwd.cc

## Purpose

`passwd.cc` implements passwd database lookup and enumeration for Cygwin. It parses `/etc/passwd`-style entries, resolves users by name, UID, or SID across configured NSS sources, exposes POSIX APIs such as `getpwuid`, `getpwnam`, `getpwent`, and reentrant variants, and supports filtered enumeration used by `mkpasswd`. It also implements `getpass`.

## Important APIs and Data Structures

- `pwdgrp::parse_passwd`, `init_pwd`, and `find_user` manage passwd records in a `pwdgrp` cache. Each parsed `pg_pwd` stores a `struct passwd`, copied string storage length, and an optional SID extracted from the GECOS field.
- Internal lookup APIs: `internal_getpwsid`, `internal_getpwsid_from_db`, `internal_getpwnam`, and `internal_getpwuid` search caches first and then configured sources.
- Public lookup APIs: `getpwuid`, `getpwuid_r`, `getpwnam`, and `getpwnam_r`.
- Enumeration state: static `pw_ent pwent`, base `pg_ent` state machine, and `pw_ent` enumeration methods.
- `pg_ent::setent`, `getent`, `endent`, `clear_cache`, `enumerate_file`, `enumerate_builtin`, `enumerate_sam`, and `enumerate_ad` implement ordered source traversal.
- `pw_ent::enumerate_caches`, `enumerate_local`, and `getpwent` specialize enumeration for passwd records.
- Filtered enumeration functions `setpwent_filtered`, `getpwent_filtered`, and `endpwent_filtered` allocate a separate `pw_ent` for `mkpasswd`-style callers.
- `getpass` reads a password from `/dev/tty` when possible with echo and signal generation disabled.

## Control Flow

Parsing a passwd line pulls colon-separated fields in POSIX order: name, password, UID, GID, GECOS, home directory, and shell. It stores the string span length for later copying and tries to extract a SID from `pw_gecos`.

Lookup functions initialize NSS state through `cygheap->pg.nss_init()`, then check caches in configured order: cygserver cache, passwd file cache, and Windows database cache. If not found, they query the same sources in order by adding from cygserver, refreshing/checking the file cache, or fetching from Windows/SAM/AD through optional LDAP context. `internal_getpwuid` has a special fallback for `ILLEGAL_UID`.

The non-reentrant `getpwuid` and `getpwnam` copy an internal cached `pg_pwd` into static `app_pw` storage using `getpw_cp`, rebasing string pointers into a private buffer. Reentrant variants validate caller-provided pointers, compute required string storage, copy scalar IDs, and pack strings into the caller's buffer.

Enumeration starts at `from_cache`, then progresses through file, builtins, local machine, SAM, and AD depending on NSS enumeration flags. Each state either yields one entry or advances to the next state. File enumeration reads cached file lines; builtin enumeration synthesizes well-known accounts; SAM enumeration calls `NetUserEnum`/`NetGroupEnum`; AD enumeration uses `cyg_ldap` over primary and trusted domains. Passwd-specific local enumeration is currently a stub returning `NULL`.

`getpass` opens `/dev/tty` as the preferred input/output stream, falls back to standard streams, disables `ECHO` and `ISIG`, prints the prompt, reads into TLS password storage, strips CR/LF, restores terminal settings, and closes the tty via pthread cleanup.

## Dependencies

- Cygwin NSS/cache infrastructure on `cygheap->pg`, including passwd caches for cygserver, file, and Windows sources.
- Security/SID helpers such as `cygsid`, `cygpsid`, well-known SIDs, `RtlCopySid`, SID subauthority accessors, and Windows account fetch helpers.
- Windows networking APIs from `<lm.h>`: `NetUserEnum`, `NetGroupEnum`, `NetApiBufferFree`, and related structures.
- LDAP integration through `cyg_ldap` for AD enumeration.
- Runtime helpers: `readline`-like file reader state `rl`, `fetch_account_from_windows`, `add_account_post_fetch`, `pthread_testcancel`, errno helpers, TLS password buffer, termios, fcntl, and stdio.

## Integration Points

- POSIX user lookup APIs exposed by Cygwin libc call into the internal lookup functions here.
- `mkpasswd` uses `internal_getpwsid_from_db` and the filtered enumeration functions to enumerate selected domains/sources.
- Group enumeration shares the `pg_ent` base state machine; this file implements passwd-specific parsing and passwd-specific `pw_ent` behavior.
- Windows account resolution and LDAP enumeration integrate passwd entries with Windows SAM/AD identities and Cygwin SID mapping.
- `getpass` integrates with Cygwin's `/dev/tty`, terminal driver, TLS storage, and POSIX file descriptor behavior.

## Risks

- Non-reentrant APIs use static storage and are overwritten by later calls; this is expected POSIX behavior but remains a common integration hazard.
- Reentrant functions return `ERANGE` for null arguments as well as undersized buffers, so callers cannot distinguish invalid pointers from buffer-size failure through the return code alone.
- Enumeration order and source selection depend heavily on NSS configuration; unexpected duplicates or omissions can occur when file, SAM, and AD sources overlap.
- AD/SAM enumeration depends on domain-controller topology, trusted-domain filters, and LDAP errors; failures can appear as partial enumeration or `EIO`.
- `getpwent` is explicitly non-reentrant and shares static state.
- `getpass` disables `ISIG` as well as echo during input; signal behavior during password entry is intentionally altered until attributes are restored.

## Test/Build Signals

- Build should resolve Windows networking structures, LDAP helpers, Cygwin SID helpers, `pwdgrp`/`pg_ent`/`pw_ent` class declarations, and TLS password storage.
- Unit or integration tests should cover parsing of passwd lines, lookup by name/UID/SID, case-insensitive name matching, static-copy pointer rebasing, and reentrant buffer packing.
- NSS configuration tests should exercise cache-first lookup, file refresh, Windows database fallback, and cygserver cache behavior.
- Enumeration tests should cover file, builtin, SAM, AD, default and filtered paths, and cleanup through `endpwent`.
- Terminal tests for `getpass` should verify prompt output, echo restoration, newline stripping, `/dev/tty` fallback behavior, and cleanup on cancellation.
