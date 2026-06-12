# Research: sources/llvm-project/orc-rt/include/orc-rt/TaskGroup.h

## Purpose
Provides a small synchronization primitive for tracking a group of asynchronous tasks and running completion callbacks after the group is closed and all outstanding tokens have been released.

## Important APIs and Data Structures
The main type is `TaskGroup`, with nested move-only `Token`. APIs include `getToken`, `close`, `addOnComplete`, `isComplete`, `notify`, and token move/destruction behavior that updates the group count.

## Control Flow
Callers acquire a token for each managed task. Destroying or replacing a token releases that task. `close` prevents further tokens and, if the outstanding count reaches zero, completion callbacks are drained outside the locked state.

## Dependencies
Depends on local `move_only_function`, `<cassert>`, `<memory>`, `<mutex>`, and `<vector>`. It is header-only and uses a shared implementation object to keep moved tokens valid.

## Integration Points
`Session` uses a `TaskGroup` to wait for managed-code tasks before entering shutdown. Tests can use it to model asynchronous completion without tying behavior to a dispatcher implementation.

## Risks
Risks include leaking tokens, adding callbacks after completion, acquiring tokens after close, and deadlocks if callbacks re-enter code that assumes the group mutex is still held. Move semantics must preserve exactly-once release.

## Test and Build Signals
Build signals are template/header compilation. Runtime signals are session shutdown waiting for managed tasks, and TaskGroup unit tests in the broader ORC-RT test set that cover close, token movement, and callback timing.
