# Research: sources/llvm-project/offload/liboffload/include/OffloadImpl.hpp

## Purpose
This header provides shared implementation helpers for liboffload entry points, primarily global state probes and conversion from LLVM errors to stable `ol_result_t` handles.

## Important APIs/Data Structures
It declares `llvm::offload::isTracingEnabled`, `isValidationEnabled`, and `isOffloadInitialized`. `ErrPtrT`, `ErrPtrEqual`, `ErrPtrHash`, and `ErrSetT` define storage for deduplicated `ol_error_struct_t` objects. `errorStrs()` stores deduplicated detail strings, while `errors()` stores unique error objects. `llvmErrorToOffloadError` converts `llvm::Error` into the public nullable result pointer.

## Control Flow
`llvmErrorToOffloadError` returns `nullptr` on success. On failure, it handles `llvm::StringError`, maps the error category/value to an `ol_errc_t`, interns the message in `errorStrs()`, creates an `ol_error_struct_t`, and inserts it into the global error set before returning a stable pointer.

## Dependencies
The header depends on plugin error categories, generated `OffloadAPI.h`, LLVM `Error` and string containers, and C++ owning pointers and unordered sets.

## Integration Points
`OffloadLib.cpp` defines `errorStrs()` and `errors()` and includes generated entry-point wrappers that call implementation functions and then this conversion path. `OffloadImpl.cpp` provides the runtime state probes declared here.

## Risks
The hash only uses the error code, so equality still protects correctness but collisions can grow for repeated distinct messages. The conversion assumes handled errors are `llvm::StringError`; a different error type would not be consumed by the provided handler. Returned error pointers are intentionally process-global and not freed individually.

## Test/Build Signals
Builds validate that generated API structs and plugin error categories are visible. Tests should verify null-on-success, stable repeated error pointers for duplicate code/message pairs, unknown-category mapping to `OL_ERRC_UNKNOWN`, and detail string lifetime.
