# Research: sources/rust/library/std/tests/sync/oneshot.rs

## Purpose
This is a behavioral test suite for the unstable `std::sync::oneshot` channel. It exercises single-message delivery, disconnection, nonblocking receive, timed receive/deadline receive, same-thread `!Send` payload usage, and ownership/drop behavior around undelivered messages and `SendError`.

## Important APIs/Data Structures
- `std::sync::oneshot::channel`, `Sender::send`, `Receiver::recv`, `try_recv`, `recv_timeout`, and `recv_deadline` are the primary APIs under test.
- Error contracts are checked through `RecvError`, `TryRecvError::{Empty, Disconnected}`, and `RecvTimeoutError::{Timeout, Disconnected}`.
- `DropCounter` and `DropTracker` use `Rc<RefCell<usize>>` to observe whether messages are dropped exactly once.
- `NotSend(*mut ())` confirms the channel can carry non-`Send` values when sender and receiver are used on the same thread.

## Control Flow
Tests cover both send-first and receive-first paths, with spawned threads used to delay sends or drops. Timeout tests construct empty channels and assert immediate or delayed timeout behavior. Drop tests send a tracked value, then drop the receiver or the send error wrapper to prove that payload destruction happens at the expected ownership boundary.

## Dependencies
The file depends only on standard library primitives: `std::sync::oneshot`, `std::sync::mpsc` error marker types, `std::time::{Duration, Instant}`, `std::{mem, thread}`, plus local helper structs. It does not call helper modules outside this file.

## Integration Points
These tests integrate with the Rust standard-library test harness and validate the public shape of `std::sync::oneshot`. The semantics overlap with `mpsc` error types, so changes in channel internals must preserve compatibility with these error contracts.

## Risks
Timed tests are inherently scheduling-sensitive; one test is explicitly ignored as flaky and other upper-bound timing assertions were removed. Thread sleeps are only coordination hints, so regressions in wakeups, disconnect notifications, or deadline math may appear intermittently under load.

## Test/Build Signals
Each `#[test]` is a unit test. The ignored `recv_timeout_before_send` documents known CI instability. Successful execution signals that oneshot state transitions, timeout paths, same-thread `!Send` support, and drop ownership are still correct.
