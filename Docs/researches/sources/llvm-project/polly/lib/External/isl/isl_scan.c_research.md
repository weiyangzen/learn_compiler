# Research: sources/llvm-project/polly/lib/External/isl/isl_scan.c

## Purpose
Enumerates integer points in sets/basic sets through callbacks and implements point-counting helpers on top of scanning.

## Important APIs and Data Structures
Exports `isl_basic_set_scan`, `isl_set_scan`, `isl_basic_set_count_upto`, `isl_set_count_upto`, `isl_set_count`, and `isl_set_count_val`. Uses `struct isl_scan_callback`, tableau scanning, and `isl_val` count conversion.

## Control Flow
Scanning handles zero-dimensional cases directly, constructs or uses a tableau for higher-dimensional domains, recursively enumerates feasible integer assignments, and calls the callback for each sample. Counting callbacks increment a counter and stop when a maximum is reached.

## Dependencies
Includes private context/map/vector/value headers, basis reduction, `isl_scan.h`, sequence helpers, and `isl_tab.h`. Local file signals: 328 lines; includes `isl_ctx_private.h`, `isl_map_private.h`, `isl_basis_reduction.h`, `isl_scan.h`, `isl_seq.h`, `isl_tab.h`, `isl_val_private.h`, `isl_vec_private.h`; defines none declared directly.

## Integration Points
Provides enumeration and cardinality support for ISL set clients and builds on sampling/tableau feasibility machinery.

## Risks
Enumeration can be expensive or nonterminating on unbounded sets if guards fail. Counter overflow and early-stop propagation are important for `count_upto`.

## Test and Build Signals
Tests should scan empty, singleton, bounded multi-point, zero-dimensional, and unbounded sets, plus verify count limits.
