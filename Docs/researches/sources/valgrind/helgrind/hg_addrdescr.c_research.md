# Research: sources/valgrind/helgrind/hg_addrdescr.c

## Purpose
Implementation of Helgrind-specific address description helpers used in error messages and lock descriptions.

## Important APIs/Data Structures
Exports `HG_(describe_addr)` and `HG_(get_and_pp_addrdescr)`. Uses `AddrInfo`, `DiEpoch`, `ExeContext`, Helgrind `Thread`, and heap-block metadata returned by `HG_(mm_find_containing_block)`.

## Control Flow
`HG_(describe_addr)` asserts the output `AddrInfo` is undescribed, first asks Helgrind's malloc metadata whether the address belongs to a heap block, and fills an `Addr_Block` description when found. Otherwise it delegates to Valgrind core `VG_(describe_addr)` and, for stack addresses, maps the core thread id back to Helgrind's thread message index. `HG_(get_and_pp_addrdescr)` creates an `AddrInfo`, describes it, prints it through `VG_(pp_addrinfo)`, clears allocated address-info memory, and returns whether it found more than an unknown description.

## Dependencies
Depends on Valgrind public tool headers for debug info, address info, thread state, and address-space management, plus Helgrind thread/lock metadata from `hg_lock_n_thread.h`.

## Integration Points
Called by `hg_errors.c` when printing race addresses or lock addresses, and depends on `hg_main.c` exporting malloc block lookup through `HG_(mm_find_containing_block)`.

## Risks
Heap-block lookup can be slow because comments describe linear search in normal cases. Stack thread-number remapping assumes Helgrind's admin thread list contains the matching core thread.

## Test/Build Signals
Healthy behavior is richer error output for heap, stack, global, and unknown addresses, with no leaked `AddrInfo` allocations after printing.
