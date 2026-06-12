# Research: sources/llvm-project/openmp/runtime/src/kmp_error.cpp

## Purpose

`kmp_error.cpp` implements runtime consistency checking for OpenMP construct nesting. It maintains a per-thread construct stack and reports fatal diagnostics when constructs such as `parallel`, worksharing, `ordered`, `critical`, `master`, `masked`, `reduce`, or `barrier` are illegally nested or ended out of order.

The file is active when higher-level runtime code enables consistency checks and calls the push/check/pop functions declared in `kmp_error.h`.

## Important APIs and Data Structures

- `__kmp_error_construct` and `__kmp_error_construct2` format construct-aware fatal errors using source-location metadata.
- `__kmp_allocate_cons_stack` allocates and initializes a per-thread `cons_header` with an initial stack size of `MIN_STACK`.
- `__kmp_free_cons_stack` frees the construct stack and header.
- `__kmp_push_parallel`, `__kmp_push_workshare`, and `__kmp_push_sync` push construct records onto the stack.
- `__kmp_check_workshare`, `__kmp_check_sync`, and `__kmp_check_barrier` validate whether a construct can legally begin at the current nesting point.
- `__kmp_pop_parallel`, `__kmp_pop_workshare`, and `__kmp_pop_sync` validate and remove completed constructs.
- `cons_text_c` maps `cons_type` values to human-readable construct names for diagnostics.
- `cons_header` and `cons_data` are defined elsewhere and used here through fields such as `stack_top`, `p_top`, `w_top`, `s_top`, `stack_data`, `prev`, `ident`, `type`, and `name`.

## Control Flow

Error formatting flows through `__kmp_pragma`, which converts a construct type plus `ident_t` source string into a localized pragma description. It splits the semicolon-delimited source string into file, function, and line components before calling `__kmp_msg_format`.

Stack setup starts with `__kmp_allocate_cons_stack`, which creates a sentinel `ct_none` entry at index zero and initializes separate top pointers for parallel, workshare, and sync constructs. If a push or check finds the stack full, `__kmp_expand_cons_stack` allocates a larger array and copies existing entries.

Push functions first validate nesting rules, then increment `stack_top`, fill a `cons_data` entry, chain it through the appropriate previous-top field, and update `p_top`, `w_top`, or `s_top`. Pop functions require the current top-of-stack to match the expected construct class and type, then restore the relevant top pointer from `prev` and clear the entry.

`__kmp_check_workshare` rejects a worksharing construct if the current parallel region already contains an active workshare or sync construct. `__kmp_check_sync` handles special rules for ordered regions, critical sections with the same lock/name, master/masked/reduce constructs inside workshares, and reductions inside other sync constructs. `__kmp_check_barrier` rejects barriers inside active worksharing or sync constructs.

## Dependencies

The file includes `kmp.h`, `kmp_error.h`, `kmp_i18n.h`, and `kmp_str.h`. It depends on runtime thread descriptors through `__kmp_threads[gtid]->th.th_cons`, allocation helpers, fatal diagnostics, tracing macros, debug-print buffers, and lock-owner queries for critical-section checks.

Dynamic-lock builds change the signatures of `__kmp_check_sync` and `__kmp_push_sync` to include a lock sequence value. `BUILD_PARALLEL_ORDERED` changes the handling of ordered constructs bound to parallel regions.

## Integration Points

Dispatch and ordered-loop code integrate by pushing and popping ordered sync constructs when consistency checking is enabled. Parallel-region, worksharing, single/sections, critical, master, masked, reduction, and barrier runtime paths integrate by calling the corresponding check and stack update functions.

Diagnostic integration goes through localized message identifiers such as `kmp_i18n_msg_CnsInvalidNesting`, `CnsNoOrderedClause`, `CnsExpectedEnd`, `CnsDetectedEnd`, and `CnsNestingSameName`.

The construct stack is stored on each `kmp_info_t` thread object, so thread lifecycle code must allocate and free it consistently.

## Risks

- Stack top invariants are strict. `stack_top`, `p_top`, `w_top`, and `s_top` must stay consistent or later diagnostics can report the wrong construct or access invalid entries.
- `__kmp_expand_cons_stack` allocates a new array and comments that old data is not freed, which is a known leak-like behavior if expansion happens repeatedly.
- The nesting rules encode OpenMP semantic details. Small changes can incorrectly allow illegal programs or reject valid constructs.
- Critical-section same-name detection depends on lock-owner and lock identity behavior, with a dynamic-lock variant requiring sequence values.
- Source-location parsing assumes the runtime `ident_t->psource` semicolon format.
- Functions generally fatal on errors; tests must expect process termination rather than recoverable status.

## Test and Build Signals

Build signals should include dynamic-lock and non-dynamic-lock configurations, debug builds that compile `dump_cons_stack`, and builds with or without `BUILD_PARALLEL_ORDERED`.

Runtime tests should cover valid and invalid nesting for parallel, worksharing, ordered with and without ordered clauses, critical same-name nesting, master/masked/reduce inside worksharing constructs, barriers inside workshare or sync constructs, and mismatched construct endings.

No build or test command was run for this report; the file was inspected directly.
