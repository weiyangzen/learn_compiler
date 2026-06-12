# Research: sources/llvm-project/polly/include/polly/Support/PollyDebug.h

## Purpose

`PollyDebug.h` centralizes debug-print behavior for Polly passes. It provides a Polly-specific debug flag hook and a `POLLY_DEBUG` macro that routes debug output either through Polly's global debug setting or LLVM's typed debug machinery.

## Important APIs/Data Structures

- `bool getPollyDebugFlag()`: declaration for querying Polly's debug flag.
- `POLLY_DEBUG(X)`: macro for conditional debug execution in non-release builds.
- `DEBUG_WITH_TYPE(DEBUG_TYPE, X)`: LLVM debug facility used as the fallback when Polly's own debug flag is not active.

## Control Flow

In non-`NDEBUG` builds, `POLLY_DEBUG(X)` expands to a `do` block:

1. If `polly::getPollyDebugFlag()` is true, execute `X`.
2. Otherwise, pass `X` to `DEBUG_WITH_TYPE(DEBUG_TYPE, X)`.

In `NDEBUG` builds, the macro expands to an empty `do { } while (false)` block, so debug expressions are not executed.

## Dependencies

The header includes `llvm/Support/Debug.h` and uses LLVM's debug macro infrastructure. It also uses `using namespace llvm` inside namespace `polly`, making LLVM debug utilities available to Polly debug call sites that include this header.

## Integration Points

Pass implementation files include this header after setting `DEBUG_TYPE`. The macro assumes `DEBUG_TYPE` is defined by the including source when LLVM typed debug fallback is needed.

## Risks

- `X` is not evaluated in release builds, so debug expressions must not carry required side effects.
- If a file uses `POLLY_DEBUG` without defining `DEBUG_TYPE`, the fallback path can fail to compile.
- The `using namespace llvm` directive inside namespace `polly` is broad but localized to the header's namespace scope.

## Test/Build Signals

Build behavior depends on `NDEBUG`. Debug-only output paths in sources that use `POLLY_DEBUG` should be tested through debug builds or command-line debug configurations; release builds compile the macro away.
