# Research: sources/rust/compiler/rustc_symbol_mangling/src/legacy.rs

## Purpose
This file implements rustc's legacy C++-style symbol mangling. It prints a sanitized path-like symbol with a stable 64-bit hash suffix, preserving older symbol naming behavior where requested.

## Important APIs/Data Structures
- `mangle` is the entry point for a `TyCtxt`, `Instance`, and optional instantiating crate.
- `get_symbol_hash` hashes the `DefPathHash`, item type, function signature, generic args, optional instantiating crate stable ID, and instance-kind discriminant.
- `SymbolPath` builds the `_ZN...E` nested-name sequence and appends `17h{hash}`.
- `LegacySymbolMangler` implements `Printer` and `PrettyPrinter` over `TyCtxt` to render def paths, impl paths, generic args, types, and constants.

## Control Flow
`mangle` walks upward from the instance def-id until it finds a path component with a type, erases regions, computes the stable hash, and prints the def path. It appends special textual markers for thread-local, vtable, reify, coroutine-construction, async-drop, and future-drop shims when needed. The final path is length-prefixed per component and terminated with the hash.

The custom `Printer` handles nominal types as paths, arrays and integer consts deterministically, dyn predicates without optional regions, impl paths with normalization, and path components while skipping foreign modules and constructors. `fmt::Write` sanitizes characters into assembler/linker-safe sequences and has stricter behavior for targets with strict assembly symbol naming.

## Dependencies
The file depends heavily on rustc middle type printing, stable hashing, HIR definitions, `DefId`, `CrateNum`, `Hash64`, `InstanceKind`, and tracing. It uses `bug!` for impossible type/path states.

## Integration Points
`lib.rs` selects legacy mangling for crates configured with `SymbolManglingVersion::Legacy`, except when PDB symbol-length limits force v0 fallback. The resulting names must be accepted by target assemblers and linkers and must remain demangleable enough for rustc's validation path.

## Risks
- Pretty-printer reuse is intentionally a hack; changes in type printing can affect symbol stability.
- The sanitizer must avoid unsupported assembler characters and target-specific strict naming issues.
- Unsupported or partially substituted polymorphic instances assert or panic.
- Long legacy names can exceed PDB debug-info limits, requiring caller-side fallback.

## Test/Build Signals
Signals include symbol-mangling UI/run-make tests, tests using `rustc_dump_symbol_name`, link tests involving shims and generics, and Windows/PDB builds where overly long legacy symbols are redirected to v0.
