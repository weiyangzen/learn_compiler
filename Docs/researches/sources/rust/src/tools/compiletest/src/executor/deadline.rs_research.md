# Research: sources/rust/src/tools/compiletest/src/executor/deadline.rs

## Purpose

`executor/deadline.rs` tracks per-test warning deadlines while the executor waits for test completion messages.

## Important APIs and Data Structures

- `TEST_WARN_TIMEOUT_S` sets the warning threshold to 60 seconds.
- `DeadlineQueue` holds ordered `DeadlineEntry` values.
- `DeadlineQueue::push()` records a test deadline.
- `read_channel_while_checking_deadlines()` behaves like `recv()` while invoking a timeout callback for still-running tests that pass their deadline.

## Control Flow

The executor pushes tests as they start. While waiting on the completion channel, the queue waits only until the next deadline, processes expired or stale entries after every receive attempt, emits timeout events for tests still present in the running map, and then resumes waiting.

## Dependencies

The module depends on `VecDeque`, `mpsc`, `Duration`, `Instant`, and executor-private `CollectedTest` and `TestId`.

## Integration Points

`executor.rs` owns a `DeadlineQueue` and connects timeout callbacks to `json::Listener::test_timed_out()`.

## Risks

Deadlines assume tests are pushed in nondecreasing deadline order. Entries for completed tests are lazily discarded from the front, so queue ordering is important. This only warns; it does not terminate long-running tests.

## Test and Build Signals

Runtime signals are JSON timeout events for tests running longer than 60 seconds, no missed completions while deadline checks occur, and no assertion failures from queue ordering.
