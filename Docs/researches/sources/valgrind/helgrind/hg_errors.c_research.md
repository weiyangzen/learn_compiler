# Research: sources/valgrind/helgrind/hg_errors.c

## Purpose
Core Helgrind error-management implementation: stores error extras, records Helgrind-specific error kinds, compares errors, prints text/XML diagnostics, and handles suppressions.

## Important APIs/Data Structures
Defines internal `XErrorTag` kinds such as `XE_Race`, `XE_UnlockUnlocked`, `XE_UnlockForeign`, `XE_UnlockBogus`, `XE_PthAPIerror`, `XE_LockOrder`, `XE_Misc`, and `XE_Dubious`. `XError` stores kind-specific payloads, including race address info, current/conflicting threads, lock vectors, stack contexts, pthread API details, and lock-order contexts. It also defines suppression tags `XSuppTag`, string interning through `string_table`, and persistent lock snapshots through `map_LockN_to_P`.

## Control Flow
Error recording functions initialize an `XError`, assert input sanity, snapshot mutable strings or locks where needed, and call `VG_(maybe_record_error)`. `HG_(update_extra)` lazily expands race details by converting locksets into persistent lock vectors, describing the raced address, and querying libhb's event map for a conflicting access when full history is enabled. Equality compares kind-specific stable fields. `HG_(before_pp_Error)` announces involved threads once, and `HG_(pp_Error)` prints each error kind in XML or text mode with relevant stack traces, lock summaries, and address descriptions. Suppression functions map suppression names to internal tags and match them to error kinds.

## Dependencies
Depends on Valgrind error manager, executable contexts, stack traces, WordFM maps, xarrays, debug info, address info, options/XML output, Helgrind thread/lock structures, word sets, address description helpers, and libhb event/history APIs.

## Integration Points
Registered with Valgrind's tool interface via declarations in `hg_errors.h`. Called by lock/thread/race detection code when reporting races, lock misuse, API errors, lock-order cycles, and miscellaneous diagnostics. It also provides interactive access printing via `HG_(print_access)`.

## Risks
The file snapshots `LockN` to `LockP` because original locks can be destroyed before errors print; comments acknowledge address reuse can still create bogus snapshots. Lazy race-detail lookup is expensive and depends on history level. Equality for races optionally ignores addresses, which is user-friendly but can merge distinct regtest events unless `--cmp-race-err-addrs` is enabled.

## Test/Build Signals
Healthy signals include stable Helgrind error output, correct suppression matching by names such as `Race` and `LockOrder`, accurate thread/lock announcements, and no crashes when locks involved in stored locksets have since been destroyed.
