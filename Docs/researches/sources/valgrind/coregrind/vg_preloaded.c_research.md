# Research: sources/valgrind/coregrind/vg_preloaded.c

## Purpose
This file implements client-space code for Valgrind's core preload shared object. All code here runs on the simulated CPU and is reached through redirection or load-notification mechanisms rather than normal core calls.

## Important APIs/Data Structures
- `DEFINE_GDB_PY_SCRIPT` emits `.debug_gdb_scripts` entries so GDB can discover Valgrind front-end Python commands.
- `VG_NOTIFY_ON_LOAD(freeres)(Vg_FreeresToRun to_run)` invokes weak `__gnu_cxx::__freeres` and `__libc_freeres` when requested, then notifies the core with `VG_USERREQ__FREERES_DONE`.
- `VG_NOTIFY_ON_LOAD(ifunc_wrapper)` calls an original ifunc resolver and sends `VG_USERREQ__ADD_IFUNC_TARGET` to register the resolved target.
- Darwin code defines `__crashreporter_info__`, scrubs dyld-related environment variables, and replaces `arc4random` functions.
- Solaris code replaces `block_all_signals`, `get_error`, `set_error`, and `libast.so.1` `spawnveg`; it also exposes `vg_vfork_fildes` for vfork/posix_spawn error propagation.

## Control Flow
When the preload object loads, GDB script metadata and OS-specific constructors/replacements become visible to the client loader. On program exit, the core redirects to the `freeres` notification, which calls libc/libstdc++ cleanup and reports completion through a client request. Ifunc redirections first call the original resolver, then inform the real core so future calls can redirect directly to the resolved entry. Platform replacement functions emulate or adjust library behavior that would otherwise bypass Valgrind's control.

## Dependencies
The file includes core redirection and client-request headers: `pub_core_basics.h`, `pub_core_clreq.h`, `pub_core_debuginfo.h`, and `pub_core_redir.h`. OS-specific sections include headers such as `features.h`, Darwin `crt_externs.h`, `fcntl.h`, `unistd.h`, and Solaris `spawn.h`, `syscall.h`, and signal/syscall headers.

## Integration Points
The file integrates with `m_redir` load notifications, client requests, replacement-function naming conventions, GDB front-end script discovery, libc/libstdc++ cleanup, ifunc redirection, Darwin dyld environment behavior, and Solaris syscall/signal/vfork wrappers.

## Risks
Because this code runs as simulated client code, it must avoid assuming normal core execution context. Weak libc symbols may be absent. The freeres path deliberately traps after notifying completion, so accidental fallthrough would be wrong. Environment rewriting on Darwin is sensitive to dyld version layout. Solaris vfork error propagation relies on a single-byte pipe protocol and the core setting `vg_vfork_fildes`.

## Test/Build Signals
Build signals are OS-specific preload builds. Runtime signals include libc/libstdc++ freeres behavior, ifunc resolver redirection, GDB script discovery, Darwin environment cleanup and `arc4random` behavior, Solaris signal-mask replacement, `posix_spawn`/vfork error propagation, and shell spawning through `spawnveg`.
