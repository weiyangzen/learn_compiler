# Research: sources/valgrind/drd/drd_load_store.c

## Purpose
`drd_load_store.c` instruments VEX IR memory operations and implements helper functions that detect data races at runtime. It is the bridge between Valgrind's translated client code and DRD's bitmap/vector-clock race model.

## Important APIs/Data Structures
Public functions include `DRD_(get_check_stack_accesses)`, `DRD_(set_check_stack_accesses)`, `DRD_(get_first_race_only)`, `DRD_(set_first_race_only)`, `DRD_(trace_mem_access)`, `DRD_(trace_load)`, `DRD_(trace_store)`, `DRD_(instrument)`, and `DRD_(clean_memory)`. It also defines fast static helpers for 1/2/4/8-byte loads and stores, trace helpers for `--trace-addr`, and IR instrumentation helpers for loads, stores, guarded loads/stores, dirty memory effects, CAS, and LL/SC.

## Control Flow
At translation time, `DRD_(instrument)` copies an IRSB and inserts dirty helper calls before memory operations unless instrumentation is disabled for PLT sections or stack-access filtering applies. At runtime, helper calls check whether the current thread records loads/stores, whether stack accesses should be ignored, whether bitmap access triggers a conflict, and whether the address range is suppressed. On conflict, `drd_report_race()` records `DataRaceErr`; if `--first-race-only=yes`, it suppresses that address range afterward.

## Dependencies
The file includes `drd_bitmap.c`, `drd_segment.c`, `drd_thread.c`, and `drd_vc.c` directly for inlining. It depends on bitmap conflict helpers, thread bitmap operations, vector-clock formatting, suppression/tracing functions, Valgrind VEX IR definitions, guest register offsets, and error reporting.

## Integration Points
`drd_main.c` registers `DRD_(instrument)` as the tool instrumentation callback and uses `DRD_(trace_load)`, `DRD_(trace_store)`, and `DRD_(clean_memory)` from core memory callbacks and client requests. `drd_error.c` formats `DataRaceErr` produced here. `drd.h` tracing and ignore macros affect the recording checks through `drd_clientreq.c`.

## Risks
This is hot-path code: small logic changes can affect both correctness and runtime overhead. Stack filtering uses IR pattern recognition around the stack pointer and may miss complex stack addressing. Atomic CAS is treated as a read, which suppresses atomic-vs-atomic and atomic-vs-read races while still reporting conflicts with non-atomic writes. Store-conditional operations are ignored except for tracing.

## Test/Build Signals
Tests should exercise ordinary loads/stores, guarded memory ops, dirty helpers, CAS, LL/SC on supported architectures, stack filtering, trace-address output, suppressions, and `--first-race-only`. Build signals include architecture-specific `STACK_POINTER_OFFSET` coverage and VEX IR API compatibility.
