# Research: sources/systemtap/runtime/dyninst/common_session_state.h

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/common_session_state.h`
Defines shared-memory-backed `stp_runtime_session`, accessors for atomic counters, globals, per-probe alibi/timing, contexts, and transport/session initialization in dyninst mode. It depends on shared memory, offptr, transport, session attributes, and translator-provided counts/types; integration-wise it is the core dyninst session ABI in shared memory. Risks are relocation sensitivity, heavy macro magic around offptr/global typing, and correctness dependence on `_stp_runtime_num_contexts` and allocation order.
