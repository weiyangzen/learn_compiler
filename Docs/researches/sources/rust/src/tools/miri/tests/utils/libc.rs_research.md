# Research: sources/rust/src/tools/miri/tests/utils/libc.rs

## Purpose
This utility module centralizes libc helpers for Miri tests, including errno handling, exact IO, epoll readiness, and socket setup.

## Important APIs/data structures
Important APIs/data structures include `Retry`, `errno_result`, `read_exact*`, `write_all*`, `Ev`, epoll helpers, IPv4/IPv6 socket address builders, listener/accept helpers, and libc constants. File-local definitions include `Retry`, `errno`, `errno_result`, `errno_check`, `read_exact_generic`, `read_exact`, `read_exact_array`, `read_split_slice`, `write_all_generic`, `write_all`, `Ev`, `epoll_ctl`, `epoll_ctl_add`, `check_epoll_wait`, `check_epoll_wait_noblock`, `current_epoll_readiness`, `IPV4_LOCALHOST`, `IPV6_LOCALHOST`, and others.

## Control flow
Control flow is helper-oriented: tests call into `Retry`, `errno`, `errno_result`, `errno_check`, `read_exact_generic`, `read_exact`, `read_exact_array`, `read_split_slice`, `write_all_generic`, `write_all`, `Ev`, `epoll_ctl`, which perform small filesystem, IO, libc, Miri-extern, or nondeterminism operations and return results to the caller.

## Dependencies
Direct dependencies include `use std::{fmt, io, time};`, `use std::cmp::Ordering;`, `use libc::c_int;`, `use super::*;`, `use super::*;`.

## Integration points
Integration point is Miri tests that import `tests/utils` directly or through `mod utils`; these helpers abstract unstable Miri externs and platform APIs.

## Risks
Key risks: unsafe or platform-sensitive behavior can silently change the meaning of the test if rewritten too aggressively.

## Test/build signals
Build/test signals are embedded in the test header: `#![allow(dead_code)]`. Passing means the file compiles and runs under those revisions/flags without unexpected Miri errors.
