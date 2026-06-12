# Research: sources/valgrind/memcheck/mc_errors.c

## Purpose
`mc_errors.c` implements Memcheck error metadata, printing, duplicate comparison, address description, error recording, suppression parsing/matching, and suppression-use accounting.

## Important APIs and Data Structures
- `MC_ErrorTag` enumerates Memcheck error kinds: undefined values/conditions, core memory, invalid addresses/jumps, syscall params, client checks, frees, mismatches, overlaps, leaks, mempool errors, fishy values, realloc-zero, bad alignment, unsafe zero-size, size mismatch, and alignment mismatch.
- `MC_Error` is the per-error extra payload union. It stores sizes, origin tags and origin contexts, `AddrInfo`, leak record references, function/argument names, and alignment/size mismatch details.
- `MC_(any_value_errors)` records whether uninitialized-value errors were printed so end-of-run guidance can be emitted elsewhere.
- Suppression types are represented by `MC_SuppKind`, with extra payloads `MC_LeakSuppExtra` and `MC_FishyValueExtra`.
- Leak helpers include `MC_(parse_leak_kinds_tokens)`, `MC_(all_Reachedness)`, `MC_(snprintf_delta)`, and `pp_LossRecord`.

## Control Flow
- Printing flows through `MC_(pp_Error)`, which switches on `VG_(get_error_kind)(err)`, emits text or XML, prints stack contexts, prints address info where relevant, and prints origins for undefined-value reports.
- Recording functions construct an `MC_Error` payload and call `VG_(maybe_record_error)` or, for leak records, `VG_(unique_error)`.
- `MC_(update_Error_extra)` lazily enriches stored error copies with `AddrInfo` and origin `ExeContext` data before display or suppression use.
- `describe_addr` checks client blocks, non-meta mempool chunks, current heap chunks, recently freed chunks, meta mempool chunks, and finally core address description.
- `MC_(eq_Error)` defines duplicate suppression/equivalence rules per error kind, often ignoring exact fault addresses while comparing size, syscall name, function name, or alignment fields.
- Suppression handling recognizes names in `MC_(is_recognised_suppression)`, reads optional extra lines in `MC_(read_extra_suppression_info)`, tests matches in `MC_(error_matches_suppression)`, and emits/generated extra suppression text from error data.

## Dependencies
- Includes Valgrind public tool headers for gdbserver, pool allocation, hashtables, libc helpers, options, replacement malloc, tool interface, thread state, debuginfo, xarray, address-space management, and address info.
- Depends on Memcheck-private declarations from `mc_include.h`, including `MC_Chunk`, `MC_Mempool`, `LossRecord`, leak options, stacktrace accessors, and malloc/mempool tables.
- Uses core error APIs such as `VG_(maybe_record_error)`, `VG_(unique_error)`, `VG_(get_error_extra)`, `VG_(get_error_kind)`, `VG_(get_error_where)`, and suppression accessors.

## Integration Points
- Called by generated instrumentation helpers and non-generated Memcheck runtime code to record errors.
- Uses heap metadata maintained by Memcheck malloc wrappers to describe invalid addresses and mismatched frees.
- Integrates leak-check records with the core error system while preserving custom display and suppression behavior.
- Provides standard tool-interface callbacks declared in `mc_include.h`: equality, pretty-printing, suppression recognition, suppression matching, and extra update hooks.

## Risks
- Error equivalence is intentionally coarse for some kinds; changing it can significantly alter reported error counts.
- Address description iterates hash tables and must order checks carefully because custom blocks, mempools, current heap, recently freed blocks, and metapools can overlap.
- Origin-tag decoding assumes plausible ECU layout and the low two bits as origin kind.
- Suppression parsing must remain backward-compatible, including obsolete names such as `Value0` and `BadSize`.
- XML and text output paths must stay semantically consistent while using different escaping/formatting APIs.

## Test/Build Signals
- Memcheck regression tests should validate printed messages, XML tags, suppression generation/matching, leak summaries, fishy values, bad alignment, zero-size warnings, and mismatch reports.
- Build success requires all enum names and prototypes to stay synchronized with `mc_include.h` and other Memcheck source files.
