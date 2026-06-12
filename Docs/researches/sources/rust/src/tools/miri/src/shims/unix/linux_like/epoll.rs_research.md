# Research: sources/rust/src/tools/miri/src/shims/unix/linux_like/epoll.rs

## Purpose
`epoll.rs` implements Linux-like edge-triggered epoll descriptors for Miri. It models epoll creation, interest registration, readiness updates, wait blocking, event delivery, and cleanup of interests when descriptors close.

## Important APIs and Data Structures
`Epoll` is a file description with an `interest_list`, `ready_set`, and blocked-thread `queue`.

`EpollEventInterest` stores the relevant event mask, currently active events, a vector clock used for synchronization, and user `u64` data from `epoll_event`.

`EpollReadiness` is the readiness model exposed by Unix file descriptions. It includes `epollin`, `epollout`, `epollrdhup`, `epollhup`, and `epollerr`, and converts them to target libc bitmasks.

`EpollInterestTable` is the global reverse index from watched file-description ids to epoll instances that are interested in them.

`EvalContextExt` provides `epoll_create1`, `epoll_ctl`, `epoll_wait`, `update_epoll_active_events`, and `has_epoll_host_interests`.

## Control Flow
`epoll_create1` accepts only zero or `EPOLL_CLOEXEC`, then inserts a new `Epoll` file description.

`epoll_ctl` validates the epoll fd and target fd, reads an `epoll_event`, requires `EPOLLET`, supports `EPOLLIN`, `EPOLLOUT`, `EPOLLRDHUP`, and always includes `EPOLLHUP`/`EPOLLERR`. Add operations insert a new interest and register the epoll in the global reverse index; modify updates mask and data; delete removes interest state and reverse-index entries when no interests remain for the watched file description.

`update_epoll_active_events` is called by watched descriptors whenever their readiness may change. It finds all epolls interested in that file-description id, computes the active event bitmask through `UnixFileDescription::epoll_active_events`, and updates each relevant interest.

`epoll_wait` returns immediately for timeout zero or existing ready events. Otherwise it records the current thread in the epoll queue and blocks it until readiness or timeout. `return_ready_list` writes ready `epoll_event` entries, synchronizes vector clocks, removes delivered edge-triggered events from `ready_set`, and writes the delivered count.

## Dependencies
The file depends on Miri's file-description table, weak/strong fd references, interpreter thread blocking, timeouts, vector clocks, libc layouts/constants, and `UnixFileDescription` readiness hooks.

## Integration Points
`linux/foreign_items.rs` dispatches `epoll_create1`, `epoll_ctl`, and `epoll_wait` here. `fd.rs` exposes the readiness hook on all Unix file descriptions. `eventfd.rs` calls `update_epoll_active_events` when its counter changes. Other descriptors that can be watched by epoll must implement `epoll_active_events`.

`EpollInterestTable::remove_epolls` is part of descriptor lifecycle cleanup, removing stale interests when watched file descriptions are destroyed.

## Risks
Only edge-triggered epoll is supported; level-triggered and flags beyond the modeled subset are unsupported. Correctness depends on every watched descriptor calling `update_epoll_active_events` when readiness changes. The ready-set logic keys interests by both file-description id and fd number, so fd duplication and close behavior must preserve those identities. Debug assertions perform fd lookups by id and assume interested descriptors remain registered.

## Test and Build Signals
Signals include tests for epoll create/control/wait, duplicate fd registrations, close cleanup, eventfd readiness, timeout behavior, and blocked-thread wakeups. Build signals include libc `epoll_event` layout compatibility and imports of file-description reference types.
