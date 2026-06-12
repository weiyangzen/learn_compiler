# Research: sources/rust/tests/ui/target-feature/feature-hierarchy.rs

## Purpose
This Rust UI fixture covers target_feature attribute, cfg, and target flag validation. It is a build-pass test centered on `unreachable`, `do_or_die`, `check_neon_not_sve2`, `check_sve2_includes_neon` and primarily validates successful compilation, emitted artifacts, or runtime assertions.

## Important APIs/Data Structures
- Functions and methods declared in the test: `unreachable`, `do_or_die`, `check_neon_not_sve2`, `check_sve2_includes_neon`, `check_v60_not_v68`, `check_v68_implies_v60`, `check_hvxv66_implies_hvx_and_zreg`.
- Local types, traits, aliases, or unions: No named items in this category.
- Constants and statics: `_`.
- Macro definitions: `cfg`, `assert`.
- Attributes that shape the test surface: `stable(feature = "test", since = "1.0.0")`, `rustc_const_stable(feature = "test", since = "1.0.0")`, `rustc_intrinsic`, `rustc_builtin_macro`, `cfg(aarch64_neon)`, `cfg(aarch64_sve2)`, `cfg(hexagon_v60)`, `cfg(hexagon_v68)`, `cfg(hexagon_hvxv66)`.
- Conditional compilation expressions: `aarch64_neon`, `aarch64_sve2`, `hexagon_v60`, `hexagon_v68`, `hexagon_hvxv66`, `target_feature = "neon"`, `not(target_feature = "sve2"`, `target_feature = "sve2"`, plus 16 more.
- Target-feature APIs are exercised through `#[target_feature]`, `cfg(target_feature)`, target-specific feature gates, and rustc `-C target-feature` flags.

## Control Flow
The main path is compiler configuration: compiletest passes target flags or revisions, rustc validates feature availability and ABI compatibility, and only small item bodies are needed to attach attributes or force code generation.

## Dependencies
- Direct imports or extern crates: `minicore::*`, `minicore`.
- Path modules or module declarations: No explicit helper modules.
- Harness/compiler dependencies: Rust UI compiletest harness; compiletest directives; nightly feature gates: intrinsics, rustc_attrs, no_core, staged_api; target specification tables, LLVM component availability, and rustc target option validation.

## Integration Points
The file integrates through the Rust `tests/ui` compiletest surface, with behavior encoded in source annotations, attributes, and small Rust declarations. Compiletest directives configure the mode and environment: `revisions: aarch64-neon aarch64-sve2`, `revisions: hexagon-v60 hexagon-v68 hexagon-hvxv66`, `[aarch64-neon] compile-flags: -Ctarget-feature=+neon --target=aarch64-unknown-linux-gnu`, `[aarch64-neon] needs-llvm-components: aarch64`, `[aarch64-sve2] compile-flags: -Ctarget-feature=-neon,+sve2 --target=aarch64-unknown-linux-gnu`, `[aarch64-sve2] needs-llvm-components: aarch64`, `[hexagon-v60] compile-flags: -Ctarget-feature=+v60 --target=hexagon-unknown-linux-musl`, `[hexagon-v60] needs-llvm-components: hexagon`, `[hexagon-v68] compile-flags: -Ctarget-feature=+v68 --target=hexagon-unknown-linux-musl`, `[hexagon-v68] needs-llvm-components: hexagon`, `[hexagon-hvxv66] compile-flags: -Ctarget-feature=+hvxv66 --target=hexagon-unknown-linux-musl`, `[hexagon-hvxv66] needs-llvm-components: hexagon`, plus 3 more. Revision-specific expectations are used for `aarch64-neon`, `aarch64-sve2`, `hexagon-v60`, `hexagon-v68`, `hexagon-hvxv66`. Rustc invocation integration is visible through `[aarch64-neon] compile-flags: -Ctarget-feature=+neon --target=aarch64-unknown-linux-gnu`, `[aarch64-sve2] compile-flags: -Ctarget-feature=-neon,+sve2 --target=aarch64-unknown-linux-gnu`, `[hexagon-v60] compile-flags: -Ctarget-feature=+v60 --target=hexagon-unknown-linux-musl`, `[hexagon-v68] compile-flags: -Ctarget-feature=+v68 --target=hexagon-unknown-linux-musl`, `[hexagon-hvxv66] compile-flags: -Ctarget-feature=+hvxv66 --target=hexagon-unknown-linux-musl`. Target-specific revisions and `needs-llvm-components` annotations keep the test tied to supported backend feature tables.

## Risks
compiletest directives are part of the behavior contract and can accidentally narrow or widen coverage; target tables, LLVM feature names, and ABI-compatibility rules are platform-sensitive.

## Test/Build Signals
Compiletest directives: `revisions: aarch64-neon aarch64-sve2`, `revisions: hexagon-v60 hexagon-v68 hexagon-hvxv66`, `[aarch64-neon] compile-flags: -Ctarget-feature=+neon --target=aarch64-unknown-linux-gnu`, `[aarch64-neon] needs-llvm-components: aarch64`, `[aarch64-sve2] compile-flags: -Ctarget-feature=-neon,+sve2 --target=aarch64-unknown-linux-gnu`, `[aarch64-sve2] needs-llvm-components: aarch64`, `[hexagon-v60] compile-flags: -Ctarget-feature=+v60 --target=hexagon-unknown-linux-musl`, `[hexagon-v60] needs-llvm-components: hexagon`, `[hexagon-v68] compile-flags: -Ctarget-feature=+v68 --target=hexagon-unknown-linux-musl`, `[hexagon-v68] needs-llvm-components: hexagon`, `[hexagon-hvxv66] compile-flags: -Ctarget-feature=+hvxv66 --target=hexagon-unknown-linux-musl`, `[hexagon-hvxv66] needs-llvm-components: hexagon`, `build-pass`, `add-minicore`, plus 1 more. Feature gates: `intrinsics`, `rustc_attrs`, `no_core`, `staged_api`. Rustc/environment flags: `[aarch64-neon] compile-flags: -Ctarget-feature=+neon --target=aarch64-unknown-linux-gnu`, `[aarch64-sve2] compile-flags: -Ctarget-feature=-neon,+sve2 --target=aarch64-unknown-linux-gnu`, `[hexagon-v60] compile-flags: -Ctarget-feature=+v60 --target=hexagon-unknown-linux-musl`, `[hexagon-v68] compile-flags: -Ctarget-feature=+v68 --target=hexagon-unknown-linux-musl`, `[hexagon-hvxv66] compile-flags: -Ctarget-feature=+hvxv66 --target=hexagon-unknown-linux-musl`. Build signal: the test is expected to pass compiler checking/building without diagnostics.
