# Research: sources/uclibc-ng/include/libgen.h

## Purpose
Provides the XPG `<libgen.h>` path-component functions for directory and basename extraction.

## Important APIs/Data Structures
Declares `dirname(char *)` and `__xpg_basename(char *)`, then maps `basename` to `__xpg_basename`. No structs are defined.

## Control Flow
There is no runtime implementation here. Header flow exposes declarations inside `__BEGIN_DECLS`; the important semantic choice is the macro remap from `basename` to the XPG version, which may modify its input buffer.

## Dependencies
Depends on `<features.h>` for declarations and C/C++ linkage macros.

## Integration Points
Integrates with `<string.h>`, which may provide a GNU basename variant. Including `<libgen.h>` intentionally selects the XPG behavior under the public name.

## Risks
The input-mutating XPG semantics can surprise callers expecting GNU `basename(const char *)`. Macro substitution can also affect local identifiers named `basename`.

## Test/Build Signals
Compile tests should include `<libgen.h>` and call `dirname()`/`basename()` on writable buffers, checking behavior for paths with no slash, trailing slash, and root.
