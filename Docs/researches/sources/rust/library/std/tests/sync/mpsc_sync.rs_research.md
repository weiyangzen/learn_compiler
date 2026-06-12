# Research: sources/rust/library/std/tests/sync/mpsc_sync.rs

## Purpose
This file tests bounded `sync_channel` behavior, including rendezvous channels, buffering, send/receive timeouts, `try_send`, disconnects, iterator behavior, stress paths, and drop of unreceived payloads.

## Important APIs/Data Structures
It imports `std::sync::mpsc::*` plus `std::sync::mpmc::SendTimeoutError` for `send_timeout` error matching. It uses `sync_channel`, `SyncSender`, `Receiver`, `TrySendError`, `TryRecvError`, `RecvTimeoutError`, `Duration`, threads, and `Rc`/weak references for drop checks.

## Control Flow
Smoke tests cover capacity one and zero-capacity rendezvous behavior. Send timeout tests fill a bounded channel and expect `Timeout(value)`. Stress tests transfer many messages through zero-capacity channels. One-shot tests cover closing either side before or after send/recv. Iterator tests drain and break from receiver iteration. `send1` through `send4` cover blocking send wakeup/disconnect races. `drop_unreceived` sends an `Rc`, drops the receiver, and checks the weak reference is gone.

## Dependencies
The file depends on threads, mpsc sync channels, durations, and `RUST_TEST_STRESS`. It also references an mpmc timeout error type because timeout-capable send errors share that shape.

## Integration Points
It integrates bounded-channel blocking semantics with scheduler wakeups, timeout conversion, sender/receiver drop paths, iterator adapters, and payload destruction.

## Risks
Zero-capacity channels are highly scheduling-dependent, so tests rely on blocking semantics and channels for synchronization. Timeout tests can be slow or flaky on heavily loaded systems. Drop behavior must be immediate when the last receiver disappears.

## Test/Build Signals
Assertions check exact values, error variants, and weak-reference drop state. Stress scaling and Miri count reductions affect runtime pressure.
