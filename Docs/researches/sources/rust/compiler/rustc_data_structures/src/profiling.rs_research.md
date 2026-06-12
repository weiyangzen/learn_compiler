# Research: sources/rust/compiler/rustc_data_structures/src/profiling.rs

## Purpose
This module implements rustc self-profiling on top of `measureme`, with low overhead when profiling is disabled and selective event recording when enabled.

## Important APIs/Data Structures
Key types include `SelfProfiler`, cloneable `SelfProfilerRef`, `TimingGuard`, `VerboseTimingGuard`, `EventArgRecorder`, `QueryInvocationId`, and `TimePassesFormat`. `EventFilter` bitflags select generic activities, query providers, cache hits, incremental cache loads, LLVM events, argument recording, and artifact sizes.

## Control Flow
`SelfProfiler::new` creates output directories, opens a measureme profiler, allocates event-kind strings, and parses filters. `SelfProfilerRef::exec` checks the local filter mask and jumps to a cold non-inlined path only when recording is needed. Timing guards record interval events on drop or finish with virtual query IDs. Query cache hits can be aggregated in atomics and flushed at session end.

## Dependencies
The module uses `measureme`, `parking_lot::RwLock`, `smallvec`, `tracing`, `FxHashMap`, `outline`, platform RSS APIs, and `sync::AtomicU64`.

## Integration Points
Compiler query execution, incremental loading, artifact emission, and `-Z time-passes` use this API. Query invocation IDs are mapped to concrete strings later to keep hot paths cheap.

## Risks
Event filter names must stay in sync with rustc session option help. `generic_activity_with_arg_recorder` panics if argument recording is enabled but the closure records no args. RSS reporting is platform-specific and may return `None`.

## Test/Build Signals
Local tests cover JSON formatting for time-passes entries. Broader behavior is integration-tested through self-profile output consumers.
