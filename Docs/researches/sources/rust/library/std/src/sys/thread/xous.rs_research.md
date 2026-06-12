# Research: sources/rust/library/std/src/sys/thread/xous.rs

## Purpose
`thread/xous.rs` implements Rust thread creation and timing for Xous. It creates Xous threads with explicit stack handling, supports join, and delegates sleep/yield/parallelism to Xous services.

## Important APIs/Data Structures
- `Thread { thread_id }` stores the Xous thread identifier.
- `DEFAULT_MIN_STACK_SIZE`, `MIN_STACK_SIZE`, and `GUARD_PAGE_SIZE` define stack layout constraints.
- `Thread::new` and `join`.
- Free functions `available_parallelism`, `yield_now`, and `sleep`.
- Uses a thread entry trampoline and low-level assembly where required.

## Control Flow
Thread creation allocates or configures a stack with guard-page constraints, transfers a boxed `ThreadInit` to a Xous thread entry, and returns the thread ID. The entry initializes Rust thread state and runs the closure. Join waits for thread completion through Xous. Yield invokes `do_yield`, and sleep uses ticktimer service calls.

## Dependencies
- Xous FFI including thread creation, joining, yielding, and scalar calls.
- `TicktimerScalar` and `ticktimer_server`.
- `ThreadInit`, `Duration`, `io`, and `NonZero`.

## Integration Points
- Selected by `thread/mod.rs` for `target_os = "xous"`.
- Pairs with Xous mutex, condvar, and parker backends that also use ticktimer services.

## Risks
- Stack size and guard page calculations must satisfy Xous memory rules.
- Low-level trampoline/assembly must preserve calling convention and ownership of `ThreadInit`.
- Ticktimer service failure affects sleep and synchronization liveness.

## Test/Build Signals
- Xous tests should cover spawn/join, stack-size edge cases, yield, sleep, and available parallelism.
- Runtime tests should confirm guard pages and thread cleanup work under repeated spawning.
