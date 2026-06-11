# Research: sources/mold/third-party/xxhash/xxh_x86dispatch.h

Source group: `group-007426-fc6d15f0bac5`
Grouped report: `Docs/researches/groups/group-007426-fc6d15f0bac5_research.md`

## `sources/mold/third-party/xxhash/xxh_x86dispatch.h`
Purpose: public header for the x86 dispatcher, exposing dispatch entrypoints and optionally remapping standard XXH3 names to them.

Important symbols/configuration:
- Declares `XXH_featureTest()` plus dispatched 64-bit and 128-bit XXH3 APIs.
- `#ifndef XXH_DISPATCH_DISABLE_REPLACE` block undefines and redefines `XXH3_64bits`, `XXH3_64bits_withSeed`, `XXH3_64bits_withSecret`, `XXH3_64bits_update`, `XXH128`, `XXH3_128bits`, `XXH3_128bits_withSeed`, `XXH3_128bits_withSecret`, and `XXH3_128bits_update`.

Dependencies:
- Includes `xxhash.h` for types and base declarations.

Integration role:
- Lets consumers opt into runtime dispatch by including this header instead of just `xxhash.h`.
- Macro replacement keeps call sites unchanged while redirecting linkage to dispatcher-backed symbols.

Risks:
- Macro replacement is invasive: including order matters, and downstream code expecting raw `XXH3_*` identifiers may see unexpected remapping.
- `XXH128` is aliased specifically to `XXH3_128bits_withSeed_dispatch`, which matches xxHash naming conventions but is easy to miss when reading call sites.
- This header only makes sense when linked with `xxh_x86dispatch.c`; otherwise declarations/macros create unresolved symbol risk.

Study notes:
- This file is the build-time contract for the dispatcher mechanism; the `.c` file holds the runtime logic.
