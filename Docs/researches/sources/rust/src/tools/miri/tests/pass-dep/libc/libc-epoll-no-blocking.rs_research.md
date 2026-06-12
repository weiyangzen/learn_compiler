# Research: sources/rust/src/tools/miri/tests/pass-dep/libc/libc-epoll-no-blocking.rs

## Purpose

Platform-dependent libc pass test for libc-epoll-no-blocking.rs. It exercises Miri libc shims for filesystem, descriptor, environment, memory, random, or blocking-I/O behavior.

## Important APIs/Data Structures

- Important local functions: `main`, `check_epoll_wait`, `test_epoll_socketpair`, `test_epoll_ctl_mod`, `test_epoll_ctl_del`, `test_two_epoll_instance`, `test_two_same_fd_in_same_epoll_instance`, `test_epoll_eventfd`, `test_epoll_socketpair_both_sides`, `test_closed_fd`, `test_not_fully_closed_fd`, `test_event_overwrite`, ...
- Uses `Arc` and/or `Weak` reference-counting APIs across threads.
- libc APIs/constants referenced: `epoll_event`, `epoll_wait`, `epoll_create1`, `socketpair`, `AF_UNIX`, `SOCK_STREAM`, `close`, `EPOLLIN`, `EPOLLOUT`, `EPOLLET`, `epoll_ctl`, `EPOLL_CTL_ADD`, `EPOLL_CTL_DEL`, `dup`, `EFD_NONBLOCK`, `EFD_CLOEXEC`, `eventfd`, `read`, ...

## Control Flow

- Entry is `main`; it runs the local helper functions in file order and relies on assertions or expected panics for validation.
- The flow is a sequence of direct OS/libc calls with assertions after each return value, errno/status code, or side effect.
- Local functions visible in this file: `main`, `check_epoll_wait`, `test_epoll_socketpair`, `test_epoll_ctl_mod`, `test_epoll_ctl_del`, `test_two_epoll_instance`, `test_two_same_fd_in_same_epoll_instance`, `test_epoll_eventfd`, `test_epoll_socketpair_both_sides`, `test_closed_fd`, ...

## Dependencies

- Rust imports include `use std::convert::TryInto`, `use libc_utils::epoll::*`, `use libc_utils::*`.
- Relies on platform-dependent Miri shims and target filters; behavior can differ by OS, descriptor model, or isolation mode.

## Integration Points

- Integrated as a pass-dep libc test; it checks Miri behavior against libc-like return values, errno, file descriptors, and filesystem state.
- Compiletest directives at the top of the file select revisions, targets, flags, and stderr normalization for this integration point.

## Risks

- Contains unsafe code; pointer provenance, initialization, aliasing, and C ABI assumptions are part of what the test is exercising.
- Target gating is essential because OS APIs, errno values, and blocking semantics are not portable.

## Test/Build Signals

- Compiletest directives: `//@only-target: linux android illumos`.
- The file is expected to pass when interpreted by the matching Miri test harness and target filters.
- In-file validation points include `panic!("epoll_wait failed: {}", std::io::Error::last_os_error());`; `assert_eq!(got_notifications, expected_notifications, "got wrong notifications");`; `assert_eq!(res, 0);`; `assert_eq!(res, 0);`; `assert_ne!(epfd1, -1);`; `assert_ne!(epfd2, -1);`; ...
