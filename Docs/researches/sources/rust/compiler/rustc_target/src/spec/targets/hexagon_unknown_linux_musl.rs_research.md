# Research: sources/rust/compiler/rustc_target/src/spec/targets/hexagon_unknown_linux_musl.rs
## Purpose
This source file defines the `hexagon_unknown_linux_musl` rustc target specification. Its single public entry point constructs a `Target` for `hexagon-unknown-linux-musl`, described in metadata as `Hexagon Linux with musl 1.2.5`. The target is in the Hexagon family, uses `arch` value `Arch::Hexagon`, declares pointer width `32`, and supplies data layout `concat!( "e-m:e-p:32:32:32-a:0-n16:32-i64:64:64-i32:32"`. Metadata in this file reports tier `Some(3)`, host-tools support `Some(false)`, and standard-library support `Some(true)`.

## Important APIs and Data Structures
- `pub(crate) fn target() -> Target` is the module entry point used by the target-spec registry to obtain this target definition.
- `Target` carries the LLVM target triple, metadata, pointer width, data layout, architecture enum, and target options.
- `TargetMetadata` records user-facing support metadata such as description, tier, `host_tools`, and `std`.
- `TargetOptions` or a base options value provides ABI, CPU/features, linker behavior, atomics, relocation, panic, sanitizer, and platform defaults as present in this file.
- Directly observed fields and option values:
- `llvm_target`: `"hexagon-unknown-linux-musl"`
- `arch`: `Arch::Hexagon`
- `pointer_width`: `32`
- `data_layout`: `concat!( "e-m:e-p:32:32:32-a:0-n16:32-i64:64:64-i32:32"`
- `description`: `Some("Hexagon Linux with musl 1.2.5")`
- `tier`: `Some(3)`
- `host_tools`: `Some(false)`
- `std`: `Some(true)`
- `cpu`: `"hexagonv60"`
- `features`: `"-small-data,+hvx-length128b"`
- `max_atomic_width`: `Some(32)`
- `linker_flavor`: `LinkerFlavor::Gnu(Cc::Yes, Lld::No)`
- Mutations before returning the target:
- `base.cpu = "hexagonv60"`
- `base.max_atomic_width = Some(32)`
- `base.features = "-small-data,+hvx-length128b"`
- `base.has_rpath = true`
- `base.linker = Some("hexagon-unknown-linux-musl-clang")`
- `base.linker_flavor = LinkerFlavor::Gnu(Cc::Yes, Lld::No)`
- `base.c_enum_min_bits = Some(8)`

## Control Flow
The `target()` function first prepares an options value, commonly by calling a base constructor or `TargetOptions` helper, then applies the observed assignments/helper calls, and finally returns a `Target` literal. There is no data-dependent branching in this file; construction is deterministic and all behavior is encoded in constants and option mutations. The final `Target` combines `hexagon-unknown-linux-musl`, `Arch::Hexagon`, pointer width `32`, and `cpu`="hexagonv60", `features`="-small-data,+hvx-length128b", `max_atomic_width`=Some(32).

## Dependencies
The file depends only on items referenced from `crate::spec` and, when present, `crate::spec::base` constructors. Imported spec items observed in this file:
- `Arch`
- `Cc`
- `LinkerFlavor`
- `Lld`
- `Target`
- `TargetMetadata`
- `base`
Base option constructors or base helpers referenced by name:
- `base::linux_musl::opts()`
This report intentionally does not inspect those dependency implementations; it records only the dependency names and uses visible in the listed source file.

## Integration Points
- The module integrates with rustc's target-spec registry through `target()`, making `hexagon_unknown_linux_musl` available as a built-in target definition.
- `llvm_target` `hexagon-unknown-linux-musl` and `data_layout` `concat!( "e-m:e-p:32:32:32-a:0-n16:32-i64:64:64-i32:32"` are passed through to LLVM/codegen and must match the declared `Arch` and ABI options.
- Metadata fields affect how the compiler reports target support level, whether host tools are expected, and whether `std` is considered available for this target.
- Base options provide the platform contract inherited by this target; explicit mutations in this file specialize that contract for this exact triple.

## Risks
- The LLVM triple, pointer width, and data layout must stay aligned; a mismatch changes ABI, pointer/address-space behavior, or LLVM lowering.
- OS/environment base options and linker flavor are integration-critical; the module relies on the named base constructor or explicit linker args for platform conventions.
- Because this module is declarative and small, review should focus on exact constants rather than algorithmic behavior: target triple spelling, layout string, feature string, ABI, atomics, and inherited base options.

## Test and Build Signals
- A compiler build that includes `rustc_target` validates that imported spec items, enum variants, field names, and helper calls still type-check.
- A target-spec smoke check should confirm that `hexagon_unknown_linux_musl` resolves to LLVM triple `hexagon-unknown-linux-musl`, pointer width `32`, arch `Arch::Hexagon`, and the visible metadata values from this file.
- The `std` metadata value `Some(true)` is a build-planning signal: changes should be checked against whether the standard library is actually built or intentionally unavailable for this target.
- Link tests or command-line inspection should verify that the expected linker flavor and pre/post-link arguments are emitted.
- Codegen smoke tests should inspect target cfgs and emitted LLVM attributes for the declared CPU/features/ABI values.
- Atomic operation tests should align with the declared `max_atomic_width` and `atomic_cas` behavior.
- This source file has no local unit tests; confidence comes from rustc target-spec compilation, target JSON/printing checks, and cross-compile/link smoke tests for crates appropriate to the target.
