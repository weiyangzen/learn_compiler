# Research: sources/rust/compiler/rustc_codegen_ssa/src/back/mod.rs

## Purpose
`back/mod.rs` is the module root for the rustc_codegen_ssa backend support layer. It declares backend submodules and exposes a helper for deriving the LLVM target triple that should be passed to backend tooling.

## Important APIs/Data Structures
- Public modules: `apple`, `archive`, `link`, `lto`, `metadata`, `rmeta_link`, `symbol_export`, and `write`.
- Crate-private modules: `command`, `linker`, and `rpath`.
- `versioned_llvm_target(sess: &Session) -> Cow<'_, str>` returns the target LLVM triple, with Darwin deployment version information added when required.

## Control Flow
The module declarations make the backend components available to the rest of `rustc_codegen_ssa`. `versioned_llvm_target()` checks `sess.target.is_like_darwin`; Darwin targets call `apple::add_version_to_llvm_target()` with the base LLVM target and session deployment target, while all other targets borrow `sess.target.llvm_target` unchanged.

## Dependencies
- `rustc_session::Session` provides target information and Apple deployment target data.
- The local `apple` module provides target-version composition for Darwin-like platforms.
- Uses `std::borrow::Cow` to avoid allocating for non-Darwin targets.

## Integration Points
- Codegen backends can use `versioned_llvm_target()` when creating target machines or passing triples to LLVM-oriented tooling.
- The helper is tied to Apple support in `apple.rs` and metadata generation in `metadata.rs`, both of which need consistent deployment-target semantics.
- Module visibility controls which backend internals are public to other compiler crates and which remain implementation details.

## Risks
- Only Darwin-like targets receive versioned triples here; the FIXME notes that other targets may also need version-bearing triples in the future.
- Incorrect deployment target composition can affect cross-language LTO, Mach-O load command generation, and optimization choices.
- Visibility changes in this root can unintentionally expose or hide backend internals.

## Test/Build Signals
- Darwin target builds should show versioned LLVM triples consistent with the configured deployment target.
- Non-Darwin builds should avoid allocation and preserve the unmodified target triple.
- Module-level build signals are simple: all declared submodules must compile and their visibility must satisfy downstream imports.
