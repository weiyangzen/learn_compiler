# Research: sources/llvm-project/offload/plugins-nextgen/common/include/OffloadError.h

## Purpose
`OffloadError.h` defines the LLVM error type and `std::error_code` integration used by next-generation plugins for generated offload error codes. It centralizes creation of formatted plugin errors with the common offload error category.

## Important APIs/Data Structures
- `error::ErrorCode` is generated from `OffloadErrcodes.inc` using the `OFFLOAD_ERRC` macro.
- `std::is_error_code_enum<error::ErrorCode>` enables standard error-code conversion.
- `error::OffloadErrCategory()` returns the shared category implemented in the plugin common library.
- `error::make_error_code(ErrorCode)` maps an enum value to `std::error_code`.
- `error::OffloadError` derives from `llvm::ErrorInfo<OffloadError, llvm::StringError>` and carries the generated error code plus message.
- `createOffloadError` overloads build formatted errors, plain string errors, or context-wrapped errors from another `llvm::Error`.

## Control Flow
Generated error-code names are included into the `ErrorCode` enum at compile time. Callers create an error by passing an `ErrorCode` and message or printf-style format. The helper formats into a string buffer and returns `llvm::make_error<OffloadError>`. When wrapping another error, the helper consumes it, appends its message only if it is an LLVM `StringError`, and produces a new `OffloadError` with the requested context.

## Dependencies
- Generated `OffloadErrcodes.inc` from the common CMake TableGen step.
- LLVM `Error`, `StringError`, `ErrorInfo`, `Twine`, formatting, and error handling utilities.
- An implementation of `OffloadErrCategory()` and `OffloadError::ID` in the common plugin static/object library.

## Integration Points
- Used by plugin helper methods such as `Plugin::error` and target-specific HSA/CUDA/Level Zero error conversion paths.
- Shares error code definitions with liboffload through the common TableGen source.
- Allows LLVM-style `Error` propagation while retaining standard `std::error_code` category semantics.

## Risks
- If generated `OffloadErrcodes.inc` is missing or out of sync with liboffload, plugins can fail to build or report incompatible codes.
- The wrapper overload discards non-`StringError` details except for the supplied context.
- The comment mentions DIA SDK, which appears stale for this offload plugin context and could confuse maintainers.
- Formatted helper relies on callers providing valid printf-style format strings and matching arguments.

## Test/Build Signals
- Build requires successful generation and inclusion of `OffloadErrcodes.inc`.
- Tests should verify category identity, enum-to-error-code conversion, formatted message text, plain string construction, and wrapping behavior for string and non-string LLVM errors.
- Runtime diagnostics should show stable generated error codes and useful messages when target plugins map backend failures.
