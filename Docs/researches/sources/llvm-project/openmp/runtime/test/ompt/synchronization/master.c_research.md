# Research: sources/llvm-project/openmp/runtime/test/ompt/synchronization/master.c

## Purpose

Validates the legacy `ompt_callback_master` callback using a private OMPT tool. It checks master begin/end events and source return-address reporting for a `#pragma omp master` block.

## Important APIs/Data Structures

- `USE_PRIVATE_TOOL` enables file-local callback definitions.
- `on_ompt_callback_master()` prints begin/end events based on `ompt_scope_endpoint_t`.
- `ompt_initialize()` registers `ompt_callback_master` and obtains `ompt_get_unique_id()`/`ompt_get_thread_data()`.
- A two-thread `#pragma omp parallel` region contains the `master` block.

## Control Flow

The master thread enters the master block, prints a fuzzy address and increments `x`, then all threads print a current address after the block. The private tool reports master begin and end, and FileCheck matches those code pointers to the printed addresses.

## Dependencies

Requires OMPT, `callback.h`, `<omp.h>`, and FileCheck. GCC is XFAIL because its codegen does not call the runtime for the master construct as expected.

## Integration Points

Provides coverage for a private OMPT tool and the older master callback path, complementing `masked.c`.

## Risks

This path can diverge from masked handling or be optimized away by compiler codegen. The private tool aborts on invalid begin/end endpoints, making endpoint correctness visible.

## Test/Build Signals

Success means `ompt_callback_master` registers, begin/end events fire only for the master, and callback code pointers match fuzzy/current address probes.
