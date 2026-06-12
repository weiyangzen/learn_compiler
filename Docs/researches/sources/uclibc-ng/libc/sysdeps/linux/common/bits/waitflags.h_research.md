# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/waitflags.h
## Purpose
Defines wait-family option flags exposed through `<sys/wait.h>`.

## Important APIs/Data Structures
Key constants include `WNOHANG`, `WUNTRACED`, `WCONTINUED`, `and Linux-specific __W*` flags.
Notable symbols/macros detected in this file:
- `WNOHANG`
- `WUNTRACED`
- `WSTOPPED`
- `WEXITED`
- `WCONTINUED`
- `WNOWAIT`
- `__WNOTHREAD`
- `__WALL`
- `__WCLONE`

## Control Flow
The file is consumed by preprocessing: include guards and feature macros select which declarations or constants are visible for the active uClibc configuration. There is no runtime control flow; behavior changes at compile time through `#if` branches and included architecture/kernel headers.

## Dependencies
- No direct include dependencies are visible in this source; it is driven by macro inclusion context.

## Integration Points
- Included by public uClibc headers or adjacent internal implementation files; consumers generally should include the public wrapper header rather than this `bits/` file directly.

## Risks
- ABI drift is the main risk: field order, type width, and macro values must match Linux/uClibc public contracts for every supported architecture.
- Feature-test and configuration branches can expose different layouts, so changes must be checked under large-file, time64, locale, wchar, and threading configurations as applicable.

## Test/Build Signals
- Compile coverage for the uClibc configuration matrix is the primary signal because many paths are preprocessor-selected.
