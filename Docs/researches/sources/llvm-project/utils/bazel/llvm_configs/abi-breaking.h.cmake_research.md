# Research: sources/llvm-project/utils/bazel/llvm_configs/abi-breaking.h.cmake

## Purpose
CMake template for LLVM's ABI-breaking-checks header, controlling whether headers introduce ABI-affecting checks and link-time mismatch enforcement.

## Important APIs/data structures
Important macros are `LLVM_ENABLE_ABI_BREAKING_CHECKS`, `LLVM_ENABLE_REVERSE_ITERATION`, `ABI_BREAKING_EXPORT_ABI`, `LLVM_DISABLE_ABI_BREAKING_CHECKS_ENFORCING`, `LLVM_HIDDEN_VISIBILITY`, and MSVC helper stringification macros.

## Control flow
CMake expands two `#cmakedefine01` toggles.  The preprocessor then chooses export attributes for static/shared and Windows/non-Windows builds, emits MSVC `detect_mismatch` pragmas when possible, or creates weak C++ references to `EnableABIBreakingChecks`/`DisableABIBreakingChecks` for link-time mismatch detection.

## Dependencies
Includes `llvm/Config/llvm-config.h` for export annotations and relies on compiler support for `__has_attribute`, visibility attributes, weak symbols, or MSVC mismatch pragmas.

## Integration points
This generated header is included by LLVM public C++ headers and links clients against libSupport symbols that encode ABI-breaking-check status.

## Risks
Mismatched settings between LLVM and clients cause intentional link failures.  Platforms without weak-symbol support or visibility attributes have weaker enforcement, and shared-library annotation mistakes can leak or hide the sentinel symbols.

## Test/build signals
CMake configuration should produce concrete `0`/`1` macros.  Building clients with matching and intentionally mismatched ABI-check settings is the direct validation signal.
