# Research: sources/llvm-project/polly/lib/External/isl/isl_scan.h

## Purpose
Declares the scanning callback interface and scan entry points.

## Important APIs and Data Structures
`struct isl_scan_callback` contains an `add` function accepting owned `isl_vec` samples. `isl_basic_set_scan` and `isl_set_scan` consume domains and invoke the callback.

## Control Flow
No implementation flow in the header; it defines callback ownership and the public internal scan contract.

## Dependencies
Includes `isl/set.h` and `isl/vec.h`. Local file signals: 27 lines; includes `isl/set.h`, `isl/vec.h`; defines `ISL_SCAN_H`.

## Integration Points
Used by `isl_scan.c` and any internal enumeration clients.

## Risks
Callback implementations must accept ownership of each sample or free it on failure. Callers should avoid unbounded domains unless enumeration is known finite.

## Test and Build Signals
Compilation of scan users and callback-based enumeration tests validate the interface.
