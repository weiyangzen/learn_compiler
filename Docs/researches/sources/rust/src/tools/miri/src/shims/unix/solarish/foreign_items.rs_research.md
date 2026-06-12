# Research: sources/rust/src/tools/miri/src/shims/unix/solarish/foreign_items.rs

## Purpose

This file is the Solaris/Illumos-specific foreign item router for Miri. It maps Solarish libc symbol names and compatibility wrappers onto shared Unix, Linux-like epoll/eventfd, socket, thread, filesystem, and system-info shims.

## Important APIs and Data Structures

- `is_dyn_sym(name)` marks `pthread_setname_np` as dynamically resolvable.
- `EvalContextExt::emulate_foreign_item_inner` dispatches supported Solarish symbols and returns `NeedsReturn` or `NotSupported`.
- Illumos-only epoll/eventfd symbols include `epoll_create1`, `epoll_ctl`, `epoll_wait`, and `eventfd`, guarded by `assert_target_os(Os::Illumos, ...)`.
- Solarish naming wrappers include `__xnet_socketpair`, `__xnet_socket`, `__xnet7_socket`, `__xnet_bind`, `__xnet_connect`, `__xnet_getaddrinfo`, and `__xnet_getsockopt`.
- Miscellaneous symbols include `___errno`, `stack_getbounds`, `pset_info`, and `__sysconf_xpg7`.

## Control Flow

The router pattern-matches the symbol string, checks the ABI/signature, delegates to the appropriate shared shim, writes return values, and reports `NotSupported` for unknown symbols. Illumos epoll/eventfd branches assert the target OS before delegation because Solaris lacks those APIs. Thread-name branches adapt shared thread helpers to Illumos's 32-byte maximum and ERANGE/ESRCH error conventions. File branches call shared `stat`/`lstat`. Socket wrappers validate exact signatures for common X/Open network entry points and delegate to shared socket/address methods. `stack_getbounds` fills a target `stack_t` with Miri stack bounds, and `pset_info` only supports querying CPU count for `PS_MYID` with null type/list arguments.

## Dependencies

The file depends on shared Unix foreign item helpers, Linux-like epoll/eventfd shims, Unix socket and socket-address shims, thread name helpers, filesystem metadata shims, sysconf support, target libc constants, and machine state for stack bounds and CPU count.

## Integration Points

The parent Unix foreign item layer selects this router for Solaris and Illumos targets. It bridges platform-specific symbol spelling into common Unix behavior, and for Illumos it reuses the Linux-like epoll/eventfd implementations exposed by Miri.

## Risks

Solaris and Illumos differ, so APIs must be guarded carefully; epoll/eventfd are explicitly Illumos-only. Many symbols have no direct tests and may be covered only by std startup or platform smoke tests. `pset_info` is intentionally narrow and rejects masks or non-current processor sets. XNet wrappers must preserve expected signatures and names used by libc/std. Thread name limits and error codes differ from Linux and macOS.

## Test and Build Signals

Build signals are successful Solaris/Illumos Miri builds with the shared Unix traits in scope. Runtime signals include Illumos epoll/eventfd tests, Solarish std network calls through `__xnet*` wrappers, thread name set/get error-code behavior, `stack_getbounds` consumers, `available_parallelism` via `pset_info`, errno access through `___errno`, and `__sysconf_xpg7` behavior.
