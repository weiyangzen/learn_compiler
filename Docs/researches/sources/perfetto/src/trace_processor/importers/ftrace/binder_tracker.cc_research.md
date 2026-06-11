# Research: sources/perfetto/src/trace_processor/importers/ftrace/binder_tracker.cc

Source group: `group-007506-47b39bdd4529`
Grouped report: `Docs/researches/groups/group-007506-47b39bdd4529_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/binder_tracker.cc`
- Purpose: implements Binder ftrace event correlation into thread slices and flows, including recovery logic for failed synchronous transactions using binder command/return events.
- Important symbols and behavior:
  - `BinderFlagsToHuman(uint32_t)`: converts known Binder flag bits into readable text; stored alongside hex string in args.
  - `TxnFrame::State`: explicit per-thread stack state machine for sender/receiver phases around `BC_*`, `BR_*`, transaction, and reply handling.
  - `Transaction(...)`: creates sender-side slice/instant, stores `OutstandingTransaction`, updates thread state.
  - `TransactionReceived(...)`: resolves pending transaction, creates receiver-side slice, possibly ends sender reply slice, and inserts a `FlowTracker` edge.
  - `CommandToKernel(...)` / `ReturnFromKernel(...)`: maintain/repair the per-thread stack, especially for failures like `kBR_DEAD_REPLY`, `kBR_FAILED_REPLY`, `kBR_FROZEN_REPLY`.
  - Locking path: `Lock`, `Locked`, `Unlock` create `binder lock waiting` / `binder lock held` slices.
  - `TransactionAllocBuf(...)`: attaches allocation args onto the transaction slice already on the thread.
- Dependencies:
  - `ProcessTracker`, `TrackTracker`, `SliceTracker`, `FlowTracker`, `TraceStorage`, string utilities, `Variadic`.
- Integration role: specialized ftrace tracker feeding thread tracks and flow tables; converts low-level Binder kernel tracepoints into higher-level transaction lifetimes.
- Risks:
  - State machine is nontrivial and event-order sensitive; missing or disabled tracepoints can cause frame stack divergence, though code tries to recover.
  - `TransactionReceived` drops unknown transaction IDs entirely.
  - `TransactionAllocBuf` blindly adds args to `transaction_slice_id_` on the thread track; if multiple relevant slices exist, attachment semantics depend on `SliceTracker::AddArgs`.
  - Outstanding transactions are moved out and erased on receive; traces with duplicate receives or lost sends will silently degrade.
- Study notes:
  - Oneway transactions become zero-duration scoped slices on both ends plus a flow; synchronous ones become a sender transaction slice and receiver reply slice.
  - Reply transactions end the sender’s open slice rather than creating a new long-lived sender-side slice.
  - Lock tracepoints are marked obsolete in comments; code still supports them.
