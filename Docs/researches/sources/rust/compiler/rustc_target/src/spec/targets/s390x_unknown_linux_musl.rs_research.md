# Research: sources/rust/compiler/rustc_target/src/spec/targets/s390x_unknown_linux_musl.rs
## Purpose
This source file defines the `s390x_unknown_linux_musl` rustc target specification. Its single public entry point constructs a `Target` for `s390x-unknown-linux-musl`, described in metadata as `S390x Linux (kernel 3.2, musl 1.2.5)`. The target is in the s390x family, uses `arch` value `Arch::S390x`, declares pointer width `64`, and supplies data layout `"E-S64-m:e-i1:8:16-i8:8:16-i64:64-f128:64-v128:64-a:8:16-n32:64"`. Metadata in this file reports tier `Some(3)`, host-tools support `Some(false)`, and standard-library support `Some(true)`.

## Important APIs and Data Structures
- `pub(crate) fn target() -> Target` is the module entry point used by the target-spec registry to obtain this target definition.
- `Target` carries the LLVM target triple, metadata, pointer width, data layout, architecture enum, and target options.
- `TargetMetadata` records user-facing support metadata such as description, tier, `host_tools`, and `std`.
- `TargetOptions` or a base options value provides ABI, CPU/features, linker behavior, atomics, relocation, panic, sanitizer, and platform defaults as present in this file.
- Directly observed fields and option values:
- `llvm_target`: `"s390x-unknown-linux-musl"`
- `arch`: `Arch::S390x`
- `pointer_width`: `64`
- `data_layout`: `"E-S64-m:e-i1:8:16-i8:8:16-i64:64-f128:64-v128:64-a:8:16-n32:64"`
- `description`: `Some("S390x Linux (kernel 3.2, musl 1.2.5)")`
- `tier`: `Some(3)`
- `host_tools`: `Some(false)`
- `std`: `Some(true)`
- `cpu`: `"z10"`
- `max_atomic_width`: `Some(128)`
- `stack_probes`: `StackProbeType::Inline`
- `supported_sanitizers`: `SanitizerSet::ADDRESS | SanitizerSet::LEAK | SanitizerSet::MEMORY | SanitizerSet::THREAD`
- Mutations before returning the target:
- `base.endian = Endian::Big`
- `base.cpu = "z10"`
- `base.max_atomic_width = Some(128)`
- `base.min_global_align = Some(Align::from_bits(16).unwrap())`
- `base.static_position_independent_executables = true`
- `base.stack_probes = StackProbeType::Inline`
- `base.supported_sanitizers = SanitizerSet::ADDRESS | SanitizerSet::LEAK | SanitizerSet::MEMORY | SanitizerSet::THREAD`

## Control Flow
The `target()` function first prepares an options value, commonly by calling a base constructor or `TargetOptions` helper, then applies the observed assignments/helper calls, and finally returns a `Target` literal. There is no data-dependent branching in this file; construction is deterministic and all behavior is encoded in constants and option mutations. The final `Target` combines `s390x-unknown-linux-musl`, `Arch::S390x`, pointer width `64`, and `cpu`="z10", `max_atomic_width`=Some(128), `supported_sanitizers`=SanitizerSet::ADDRESS | SanitizerSet::LEAK | SanitizerSet::MEMORY | SanitizerSet::THREAD.

## Dependencies
The file depends only on items referenced from `crate::spec` and, when present, `crate::spec::base` constructors. Imported spec items observed in this file:
- `Arch`
- `SanitizerSet`
- `StackProbeType`
- `Target`
- `TargetMetadata`
- `base`
Base option constructors or base helpers referenced by name:
- `base::linux_musl::opts()`
This report intentionally does not inspect those dependency implementations; it records only the dependency names and uses visible in the listed source file.

## Integration Points
- The module integrates with rustc's target-spec registry through `target()`, making `s390x_unknown_linux_musl` available as a built-in target definition.
- `llvm_target` `s390x-unknown-linux-musl` and `data_layout` `"E-S64-m:e-i1:8:16-i8:8:16-i64:64-f128:64-v128:64-a:8:16-n32:64"` are passed through to LLVM/codegen and must match the declared `Arch` and ABI options.
- Metadata fields affect how the compiler reports target support level, whether host tools are expected, and whether `std` is considered available for this target.
- Base options provide the platform contract inherited by this target; explicit mutations in this file specialize that contract for this exact triple.

## Risks
- The LLVM triple, pointer width, and data layout must stay aligned; a mismatch changes ABI, pointer/address-space behavior, or LLVM lowering.
- OS/environment base options and linker flavor are integration-critical; the module relies on the named base constructor or explicit linker args for platform conventions.
- Sanitizer declarations are consumed by compiler feature checks; over-advertising support can expose non-working instrumentation modes.
- Because this module is declarative and small, review should focus on exact constants rather than algorithmic behavior: target triple spelling, layout string, feature string, ABI, atomics, and inherited base options.

## Test and Build Signals
- A compiler build that includes `rustc_target` validates that imported spec items, enum variants, field names, and helper calls still type-check.
- A target-spec smoke check should confirm that `s390x_unknown_linux_musl` resolves to LLVM triple `s390x-unknown-linux-musl`, pointer width `64`, arch `Arch::S390x`, and the visible metadata values from this file.
- The `std` metadata value `Some(true)` is a build-planning signal: changes should be checked against whether the standard library is actually built or intentionally unavailable for this target.
- Codegen smoke tests should inspect target cfgs and emitted LLVM attributes for the declared CPU/features/ABI values.
- Atomic operation tests should align with the declared `max_atomic_width` and `atomic_cas` behavior.
- This source file has no local unit tests; confidence comes from rustc target-spec compilation, target JSON/printing checks, and cross-compile/link smoke tests for crates appropriate to the target.
