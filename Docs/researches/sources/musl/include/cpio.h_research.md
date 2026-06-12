# Research: sources/musl/include/cpio.h

## Purpose
This public musl header exposes the libc/POSIX interface for `cpio.h`. It provides user-visible declarations, feature-test controlled aliases, constants, and type requests that downstream application code includes directly.

## Important APIs/Data Structures
- Macros/constants: `_CPIO_H`, `MAGIC`, `C_IRUSR`, `C_IWUSR`, `C_IXUSR`, `C_IRGRP`, `C_IWGRP`, `C_IXGRP`, `C_IROTH`, `C_IWOTH`, `C_IXOTH`, `C_ISUID`, `C_ISGID`, `C_ISVTX`, `C_ISBLK`, `C_ISCHR`, `C_ISDIR`, `C_ISFIFO`; plus 4 more..

## Control Flow
- There is little or no standalone runtime control flow; the file is consumed at preprocessing/compilation time.
- Conditional macros and feature-test guards select which constants, aliases, and declarations become visible to including translation units.
- Any inline helpers execute only when generic musl code includes this header and calls them.

## Dependencies
- No direct `#include` dependencies are visible in this file.
- It depends on musl internal type-selection headers through `bits/alltypes.h` requests and on feature-test macros from the including translation unit.

## Integration Points
- Installed as part of the public include tree and consumed by application code as well as musl source files needing the same public API contracts.

## Risks
- Public header changes risk source or binary compatibility regressions for applications and for musl internals compiled against these declarations.
- Macro names and feature-test conditions must avoid exposing nonstandard interfaces in the wrong namespace.

## Additional Notes
- The local scan found 22 distinct macro names; this is a strong indication the file is ABI/namespace sensitive.

## Test/Build Signals
- Build signal: compile small translation units including this header under relevant feature-test macro combinations.
- Compatibility signal: check exposed prototypes/types/macros against expected POSIX, BSD, GNU, or historical libc namespace rules for this header.
