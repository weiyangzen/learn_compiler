# Research: sources/rust/compiler/rustc_target/src/spec/targets/s390x_unknown_none_softfloat.rs
## Purpose
This source file defines the `s390x_unknown_none_softfloat` rustc target specification. Its single public entry point constructs a `Target` for `s390x-unknown-linux-gnu`, described in metadata as `S390x Linux`. The target is in the s390x family, uses `arch` value `Arch::S390x`, declares pointer width `64`, and supplies data layout `"E-S64-m:e-i1:8:16-i8:8:16-i64:64-f128:64-v128:64-a:8:16-n32:64"`. Metadata in this file reports tier `Some(2)`, host-tools support `Some(false)`, and standard-library support `Some(false)`.

## Important APIs and Data Structures
- `pub(crate) fn target() -> Target` is the module entry point used by the target-spec registry to obtain this target definition.
- `Target` carries the LLVM target triple, metadata, pointer width, data layout, architecture enum, and target options.
- `TargetMetadata` records user-facing support metadata such as description, tier, `host_tools`, and `std`.
- `TargetOptions` or a base options value provides ABI, CPU/features, linker behavior, atomics, relocation, panic, sanitizer, and platform defaults as present in this file.
- Directly observed fields and option values:
- `llvm_target`: `"s390x-unknown-linux-gnu"`
- `arch`: `Arch::S390x`
- `pointer_width`: `64`
- `data_layout`: `"E-S64-m:e-i1:8:16-i8:8:16-i64:64-f128:64-v128:64-a:8:16-n32:64"`
- `description`: `Some("S390x Linux")`
- `tier`: `Some(2)`
- `host_tools`: `Some(false)`
- `std`: `Some(false)`
- `cpu`: `"z10"`
- `features`: `"+soft-float,-vector"`
- `cfg_abi`: `CfgAbi::SoftFloat`
- `max_atomic_width`: `Some(128)`
- `linker_flavor`: `LinkerFlavor::Gnu(Cc::No, Lld::Yes)`
- `panic_strategy`: `PanicStrategy::Abort`
- `relocation_model`: `RelocModel::Static`
- `stack_probes`: `StackProbeType::Inline`
- `supported_sanitizers`: `SanitizerSet::KERNELADDRESS`

## Control Flow
The `target()` function directly returns a `Target` literal. There is no data-dependent branching or local helper function: rustc receives a deterministic target definition containing `s390x-unknown-linux-gnu`, `Arch::S390x`, pointer width `64`, and `cpu`="z10", `features`="+soft-float,-vector", `cfg_abi`=CfgAbi::SoftFloat, `max_atomic_width`=Some(128), `panic_strategy`=PanicStrategy::Abort, `relocation_model`=RelocModel::Static, `supported_sanitizers`=SanitizerSet::KERNELADDRESS.

## Dependencies
The file depends only on items referenced from `crate::spec` and, when present, `crate::spec::base` constructors. Imported spec items observed in this file:
- `Arch`
- `Cc`
- `CfgAbi`
- `LinkerFlavor`
- `Lld`
- `PanicStrategy`
- `RelocModel`
- `RustcAbi`
- `SanitizerSet`
- `StackProbeType`
- `Target`
- `TargetMetadata`
- `TargetOptions`
Base option constructors or base helpers referenced by name:
- No `base::...` constructor was referenced directly.
This report intentionally does not inspect those dependency implementations; it records only the dependency names and uses visible in the listed source file.

## Integration Points
- The module integrates with rustc's target-spec registry through `target()`, making `s390x_unknown_none_softfloat` available as a built-in target definition.
- `llvm_target` `s390x-unknown-linux-gnu` and `data_layout` `"E-S64-m:e-i1:8:16-i8:8:16-i64:64-f128:64-v128:64-a:8:16-n32:64"` are passed through to LLVM/codegen and must match the declared `Arch` and ABI options.
- Metadata fields affect how the compiler reports target support level, whether host tools are expected, and whether `std` is considered available for this target.

## Risks
- The LLVM triple, pointer width, and data layout must stay aligned; a mismatch changes ABI, pointer/address-space behavior, or LLVM lowering.
- Hard-float versus soft-float settings are part of the ABI surface; changing `cfg_abi`, `llvm_floatabi`, or feature strings can break cross-linking.
- Bare-metal or freestanding targets are sensitive to `panic_strategy`, atomics, relocation model, and whether `std` is advertised.
- Sanitizer declarations are consumed by compiler feature checks; over-advertising support can expose non-working instrumentation modes.
- Because this module is declarative and small, review should focus on exact constants rather than algorithmic behavior: target triple spelling, layout string, feature string, ABI, atomics, and inherited base options.

## Test and Build Signals
- A compiler build that includes `rustc_target` validates that imported spec items, enum variants, field names, and helper calls still type-check.
- A target-spec smoke check should confirm that `s390x_unknown_none_softfloat` resolves to LLVM triple `s390x-unknown-linux-gnu`, pointer width `64`, arch `Arch::S390x`, and the visible metadata values from this file.
- The `std` metadata value `Some(false)` is a build-planning signal: changes should be checked against whether the standard library is actually built or intentionally unavailable for this target.
- Link tests or command-line inspection should verify that the expected linker flavor and pre/post-link arguments are emitted.
- Codegen smoke tests should inspect target cfgs and emitted LLVM attributes for the declared CPU/features/ABI values.
- Atomic operation tests should align with the declared `max_atomic_width` and `atomic_cas` behavior.
- This source file has no local unit tests; confidence comes from rustc target-spec compilation, target JSON/printing checks, and cross-compile/link smoke tests for crates appropriate to the target.
