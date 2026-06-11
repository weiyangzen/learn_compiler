# Research: sources/llvm-project/llvm/lib/Transforms/Utils/NameAnonGlobals.cpp

Source group: `group-006694-af42f9f8d943`
Grouped report: `Docs/researches/groups/group-006694-af42f9f8d943_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/NameAnonGlobals.cpp`
Purpose: assigns stable synthetic names to unnamed globals/aliases so ThinLTO and similar mechanisms can reference them.

Important symbols/configuration: `ModuleHasher` lazily MD5-hashes public, named, non-local functions and globals; `nameUnamedGlobals()` renames unnamed global objects and aliases to `anon.<modulehash>.<count>`.

Dependencies/integration: depends only on `Module`, `MD5`, and `ModuleUtils` include context. `NameAnonGlobalPass::run()` returns `none()` if names were added, otherwise preserves everything.

Risks: hash stability depends only on externally visible named functions/globals, so different anonymous sets in otherwise same exported surface can still share the same hash prefix; typo in API name (`nameUnamedGlobals`) is preserved as interface reality.

Study notes: intentionally minimal; it does not rename functions, only previously unnamed global objects and aliases.
