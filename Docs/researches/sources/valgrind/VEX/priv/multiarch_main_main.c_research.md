# Research: sources/valgrind/VEX/priv/multiarch_main_main.c

## Purpose
`multiarch_main_main.c` builds the normal `main_main.c` implementation in a mode where every supported guest and host architecture dispatch arm remains enabled. Its result is intended for the experimental multiarch VEX library, allowing translation between any VEX-supported guest and host pair at link time.

## Important APIs/Data Structures
- Defines `VEXMULTIARCH 1`.
- Includes `main_main.c` directly, causing all `X86FN`, `AMD64FN`, `PPC*FN`, `S390FN`, `ARM*FN`, `MIPS*FN`, `NANOMIPSFN`, and `RISCV64FN` macros in that file to expose their arguments.
- Reuses every API implemented by `main_main.c`, especially `LibVEX_Translate`.

## Control Flow
This file has no independent runtime control flow. Its compile-time control flow is the important part: defining `VEXMULTIARCH` before including `main_main.c` changes architecture-selection macros so the generated object can call all front ends and back ends.

## Dependencies
It depends entirely on `main_main.c` and all architecture-specific objects that become reachable when `VEXMULTIARCH` is active. The link command must place the multiarch library before the normal single-arch VEX library, as described in the file comments.

## Integration Points
LibVEX users choose this object by linking against `libvexmultiarch-<platform>-<os>.a` before the regular `libvex-...` archive. It exists because regular Valgrind tools assume guest and host match and do not need all architecture object files.

## Risks
The comments state multiarch support is experimental and poorly or not tested. Including a `.c` file directly can obscure symbol ownership and can break if `main_main.c` gains assumptions about being compiled only once. Multiarch builds increase link dependencies and may expose architecture code that is not normally built for the host.

## Test/Build Signals
The primary build signal is a successful multiarch archive link with all architecture objects present. Runtime smoke tests should translate at least one block for non-native guest/host combinations and exercise `LibVEX_Chain`, `LibVEX_UnChain`, and profile patch dispatch for hosts included in the archive.
