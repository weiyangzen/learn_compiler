# Research: sources/llvm-project/llvm/lib/Transforms/Utils/KCFIHash.cpp

Source group: `group-006690-9156fb01c5c2`
Grouped report: `Docs/researches/groups/group-006690-9156fb01c5c2_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/KCFIHash.cpp`
Purpose: computes 32-bit KCFI type IDs from mangled type strings, with selectable hash algorithm and ABI-compatible default.

Important symbols/configuration:
- `KCFIHashAlgorithm` handling via `parseKCFIHashAlgorithm` and `stringifyKCFIHashAlgorithm`.
- `getKCFITypeID(StringRef, KCFIHashAlgorithm)`: main exported helper.
- Internal hash implementations: deprecated-compatibility `xxHash64` path and 32-bit `FNV-1a`.
- xxHash support routines: `rotl64`, `round`, `mergeRound`, `avalanche`.

Dependencies:
- LLVM support endianness helpers and `llvm_unreachable`.

Integration role:
- ABI/binary-tooling sensitive: the chosen type-ID hash must match producer/consumer expectations for KCFI checks.
- Defaulting to `xxHash64` is explicitly preserved for backward compatibility, then truncated to lower 32 bits.

Risks:
- Any change to default algorithm or byte handling is ABI-breaking for emitted type IDs.
- `parseKCFIHashAlgorithm` silently defaults unknown names to `xxHash64`; callers must validate input elsewhere if strictness is required.
- Lower-32-bit truncation means collision properties are weaker than full 64-bit hash strength.

Study notes:
- This file is intentionally self-contained to keep hashing deterministic and toolchain-local.
- The compatibility comment is the key design constraint: correctness here is “stable reproduction,” not “best modern hash.”
