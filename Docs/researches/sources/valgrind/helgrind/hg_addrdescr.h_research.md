# Research: sources/valgrind/helgrind/hg_addrdescr.h

## Purpose
Header declaring Helgrind address-description APIs used by error reporting and lock diagnostics.

## Important APIs/Data Structures
Declares `HG_(describe_addr)(DiEpoch, Addr, AddrInfo*)`, `HG_(get_and_pp_addrdescr)(DiEpoch, Addr)`, and `HG_(mm_find_containing_block)(...)`. The heap lookup returns allocation context, Helgrind thread number, payload address, and block size for a searched data address.

## Control Flow
The header itself has no execution flow, but establishes the contract: callers initialize `AddrInfo` as undescribed, call the descriptor, and clear any allocated fields with `VG_(clear_addrinfo)`.

## Dependencies
Depends on Valgrind core types such as `DiEpoch`, `Addr`, `AddrInfo`, `ExeContext`, `UInt`, and `SizeT`, included indirectly through users' common headers.

## Integration Points
Included by `hg_addrdescr.c`, `hg_errors.c`, and any Helgrind module needing consistent address descriptions.

## Risks
`HG_(mm_find_containing_block)` is declared here but implemented/exported elsewhere, which creates a cross-module dependency that comments call an abuse of structure. Misuse of `AddrInfo` ownership can leak or double-clear nested allocations.

## Test/Build Signals
Build succeeds when all declared symbols are provided. Runtime signal is correct address detail in Helgrind error output.
