# Research: sources/llvm-project/offload/plugins-nextgen/common/src/OffloadError.cpp

## Purpose
This file implements the offload-specific LLVM error category used by `OffloadError`. It maps numeric offload error codes to stable category names and messages.

## Important APIs/data structures
- `OffloadErrorCategory` derives from `std::error_category`.
- `name()` returns the category string `llvm.offload`.
- `message(int)` switches over `ErrorCode` values generated from `OffloadErrcodes.inc`.
- `error::OffloadErrCategory()` exposes a process-local static category instance.
- `char OffloadError::ID` defines the LLVM error type identifier.

## Control flow
When code creates an `OffloadError`, the error carries a `std::error_code` from this category. Formatting or diagnostic paths call `message`, which maps the condition value through the generated `OFFLOAD_ERRC` table and aborts via `llvm_unreachable` for unknown values.

## Dependencies
The file depends on `OffloadError.h`, `llvm/Support/ErrorHandling.h`, and the generated `OffloadErrcodes.inc` list. It uses LLVM's custom error type mechanism and the C++ standard error category API.

## Integration points
`Plugin::error` and other helper routines construct offload errors used throughout the common plugin layer. The C ABI wrappers in `GenericPluginTy` convert these errors to diagnostic strings and `OFFLOAD_FAIL`.

## Risks
The message table is only as complete as `OffloadErrcodes.inc`; unknown conditions hit `llvm_unreachable`. Because this category backs user-facing diagnostics, changes to enum values or generated descriptions affect all plugin error reports.

## Test/build signals
Build coverage should ensure `OffloadErrcodes.inc` is generated and included consistently. Unit-style checks can construct each `ErrorCode` and verify category name and nonempty message strings. Runtime signals are diagnostics that include expected offload error text when plugin operations fail.
