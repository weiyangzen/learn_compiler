# Research: sources/musl/include/lastlog.h

## Purpose
Acts as musl's compatibility hook for legacy lastlog consumers; this copy intentionally forwards to `utmp.h`. The file has 1 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
The file exports no independent data structure; its main API role is forwarding or compile-time macro compatibility.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations.

## Dependencies
Direct includes: `utmp.h`.

## Integration Points
Depends on `utmp.h` for prerequisite types, constants, or architecture-specific layout.

## Risks
the header is intentionally small, so the main risk is breaking legacy include compatibility or changing the forwarded namespace.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/lastlog.h` under the default musl feature profile.
