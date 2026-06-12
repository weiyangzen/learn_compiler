# Research: sources/llvm-project/offload/liboffload/API/Common.td

## Purpose
This TableGen file defines shared liboffload API pieces: version macros, calling convention/export macros, core handles, result/error types, common structs, and initialization/shutdown functions.

## Important APIs and Data Structures
It defines `OL_VERSION_*`, `OL_APICALL`, `OL_APIEXPORT`, handle types for platform/device/context/queue/event/program/symbol, `ol_errc_t`, `ol_error_struct_t`, `ol_result_t`, `OL_SUCCESS`, `ol_code_location_t`, `ol_dimensions_t`, `ol_init_args_t`, `OL_INIT_ARGS_INIT`, `olInit`, and `olShutDown`.

## Control Flow
The API contract states `olInit` must be called first and increments an internal reference count; `olShutDown` decrements it and releases resources at zero. The TableGen file itself is declarative.

## Dependencies
It depends on `APIDefs.td` classes and later generated C/C++ code to implement the declared behavior.

## Integration Points
Every other liboffload API area relies on these handles and result/error definitions. Platform selection in `ol_init_args_t` ties initialization to platform backends.

## Risks
Error-code naming and default return behavior must match generator expectations. The API version is `0.0.1`, implying instability. Reference-counted initialization must be implemented consistently with the documentation.

## Test and Build Signals
Generated header compilation, initialization/shutdown tests, invalid call-before-init tests, and error-code printing tests validate these definitions.
