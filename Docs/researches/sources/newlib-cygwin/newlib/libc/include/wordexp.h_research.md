# Research: sources/newlib-cygwin/newlib/libc/include/wordexp.h

## Purpose
declares POSIX shell-style word expansion data structures, flags, error codes, and cleanup entry points.

## Important APIs/Data Structures
Structures observed: `_wordexp_t`. Typedefs observed: `wordexp_t`. Function declarations observed: `wordexp`, `wordfree`. Macros/constants observed: `WRDE_APPEND`, `WRDE_DOOFFS`, `WRDE_NOCMD`, `WRDE_REUSE`, `WRDE_SHOWERR`, `WRDE_UNDEF`, `_WORDEXP_H_`.

## Control Flow
Control flow is compile-time only: include guards, feature-test macros, target conditionals, and prototype visibility decide which declarations are available to callers. Runtime behavior lives in implementation files outside this header.

## Dependencies
Observed includes: `<sys/types.h>`. These provide base types, reentrancy types, locale handles, feature macros, and platform-specific declarations used by the prototypes.

## Integration Points
This header defines the ABI between shell-word expansion callers and the `wordfree` cleanup path through `wordexp_t` ownership fields.

## Risks
Because this file defines public ABI and feature visibility, changes can silently break source compatibility, hide declarations under the wrong feature macro, or mismatch platform-specific typedefs. Wrapper headers are especially risky if include guards or forwarding includes diverge from the system header they expose.

## Test/Build Signals
Build signals are header compilation and downstream libc/user tests that include `wordexp.h` under multiple feature macro combinations. For this file, the source-level signal is 53 lines with includes/prototypes only, so failures usually surface as compile, ABI, or missing-declaration errors.
