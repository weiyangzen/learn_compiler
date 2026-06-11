# Research: sources/mold/third-party/tbb/include/oneapi/tbb/detail/_aggregator.h

Source group: `group-007400-501654c55fd9`
Grouped report: `Docs/researches/groups/group-007400-501654c55fd9_research.md`

## `sources/mold/third-party/tbb/include/oneapi/tbb/detail/_aggregator.h`
- Purpose: serializes many concurrent operations through a single handler thread using a lock-free pending list plus a single active handler token.
- Important symbols: `aggregated_operation<Derived>` provides atomic `status` and `next`. `aggregator_generic<OperationType>::execute` pushes an op onto `pending_operations`; the first producer becomes handler, later producers either wait or return depending on `status`/lifetime. `aggregator<HandlerType, OperationType>` stores the handler functor. `aggregating_functor` adapts member `handle_operations`.
- Concurrency mechanics: producer insertion is CAS on `pending_operations`. Handler ownership is controlled by `handler_busy`, with `spin_wait_until_eq` and `pending_operations.exchange(nullptr)` handing off the mailbox.
- Lifetime rule: `long_life_time=false` explicitly allows the operation object to die during handling; waiting on such ops is invalid. That is an important contract for any caller building on this primitive.
- Dependencies: `_assert.h`, `_utils.h`, `<atomic>`, and optionally `profiling.h` for ITT annotations.
- Integration role: reusable internal batching primitive for container/node implementations that can aggregate mutations to reduce contention.
- Risks: correctness depends on handlers setting non-zero `status` for blocking ops. The lifetime contract is sharp-edged and easy to misuse.
- Study notes: this file is about concurrency protocol, not container semantics. Track the handoff between `pending_operations`, `handler_busy`, and op `status`.
