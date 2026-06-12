# Research: sources/rust/library/std/src/os/solaris/mod.rs

## Purpose
Declares the Solaris-specific `std::os::solaris` module surface.

## Important APIs/Data Structures
The module publicly exports `fs`, `net`, and `raw`. It applies stable raw extension metadata at the module level.

## Control Flow
There is no runtime control flow. This is a module declaration file.

## Dependencies
Depends on sibling files `fs.rs`, `net.rs`, and `raw.rs`.

## Integration Points
This is the public entry point for Solaris platform extensions. `fs` supplies metadata traits, `net` supplies Solaris Unix-socket options, and `raw` supplies deprecated raw aliases.

## Risks
Changing exports would alter Solaris platform API availability. Because `raw` is public here, deprecated aliases remain visible to downstream code.

## Test/Build Signals
Compile-time module resolution and rustdoc stability checks are the direct signals. No tests are defined in this file.
